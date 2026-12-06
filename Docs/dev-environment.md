# Dev environment notes

Practical notes for building, running, and deploying ServerCenter. ASCII punctuation only (house rule).

## Build + test

```bash
dotnet build ServerCenter.slnx      # full build of all 15 projects
dotnet test --solution ServerCenter.slnx   # 336 tests across 6 test projects (MTP runner, see global.json)
```

`dotnet build ServerCenter.slnx` is the source of truth. It is a full MSBuild that runs every code
generator and resolves every project reference (see the IDE note below).

## Code style (BUILD-ENFORCED)

House rule: **no `var`, no top-level statements** - explicit types everywhere, full classes,
file-scoped namespaces. This is not advisory: `.editorconfig` sets `csharp_style_var_* = false` +
IDE0007/0008 = warning, and `Directory.Build.props` sets `EnforceCodeStyleInBuild`, so under
`TreatWarningsAsErrors` a stray `var` or block namespace **fails the build**. Target-typed `new()` is
fine (the type is on the left of the `=`). `Program` is a full `class Program { static ... Main }`.

To auto-fix `var` in bulk (it may need 2-3 passes to converge):

```bash
dotnet format style ServerCenter.slnx --diagnostics IDE0008 --severity warn
```

## IDE shows CS0246 / CS1061 but `dotnet build` is clean

This happens with this repo. It is a stale/incomplete IDE workspace, NOT a code problem - the proof
is that `dotnet build` runs the SAME Roslyn compiler and reports zero errors, so if the errors were
real the command line would show them too.

Three reasons the VS Code C# / Roslyn language server disagrees with the build:

1. **Build-time code generation it has not run.** Grpc.Tools generates the proto types
   (`AgentMessage`, `AgentLink.AgentLinkClient`, `TriggerVmActionRequest`, ...) and CommunityToolkit.Mvvm
   generates `[ObservableProperty]` properties + `[RelayCommand]` commands. Stale generator output =>
   those types/members read as CS0246 / CS1061.
2. **`.slnx` is a new solution format** whose loader support in the C# extension is still catching up;
   if it fails to load project-to-project references, every cross-project type becomes CS0246.
3. **Post-edit staleness** - after a large `dotnet format` or a namespace move, the in-memory model
   lags disk until it re-indexes.

**Fix:** Command Palette -> ".NET: Restart Language Server" (or "Developer: Reload Window"); make sure
a build has run so `obj/` holds the generated files; update the C# / C# Dev Kit extensions for better
`.slnx` support. If an error survives a fresh language-server restart AND a clean `dotnet build`, only
then treat it as real.

## Known code-level traps

Recurring ones that have bitten more than once. Test-specific traps live in `Docs/testing.md`.

### Proto vs domain enum name clashes

The generated proto namespace (`ServerCenter.Contracts.V1`) and the Core domain **both** define
`JobState`, `LogStream`, and `AgentLiveness` (and there is a `VmState`). With both namespaces
`using`-ed, the bare name is ambiguous (CS0104).

Fixes used here: fully qualify one side (`Contracts.V1.JobState.X` or `Core.Jobs.JobState.X`), or -
in a view-model - **name the property differently from the enum type**. CommunityToolkit's
`[ObservableProperty]` on a field `_agentLiveness` generates a property `AgentLiveness`, which then
shadows the enum *type* and yields CS0120. Hence `AgentLivenessText` / `VmStateText` in the UI.

### TLS certificates need a PKCS#12 round-trip

A certificate created by `X509Certificate2.CreateFromPem` carries an **ephemeral key** that
SChannel/Kestrel cannot use. Round-trip it:

```csharp
X509CertificateLoader.LoadPkcs12(cert.Export(X509ContentType.Pkcs12), null)
```

See `CertificateAuthority.ToUsableCertificate`.

### gRPC forbids concurrent stream writes

The transport adapters (`GrpcAgentTransport`, `GrpcControllerStream`) serialize writes behind a
write lock. This is required once heartbeats and job progress can send concurrently - do not remove
it. Related: `IAgentCommandHandler.OnCommandAsync` receives the transport so a running job can stream
`JobProgress`/`CommandResult` upward, and job execution is fire-and-forget from the read loop so it
never blocks the pump.

### Avalonia 12 renames

`TextBox.Watermark` became **`PlaceholderText`** in Avalonia 12. XAML warnings do not fail the build,
so a stale name fails silently at runtime instead.

### Node id equals agent id

In the current 1:1 mapping, `EnsureNode` uses the agent id as the node id. Anything assuming a
separate node identity is premature.

## Run locally (smoke)

```bash
./Scripts/dev-stack.sh              # plaintext controller + agent + dashboard, on one box
./Scripts/run.sh ui|controller|agent
```

## Deployment / packaging status (IMPORTANT - not all three "release")

- **Agent: RELEASED by CI.** `release-agent.yml` publishes a GitHub release `agent-v<version>` on push
  (version-gated on `VersionPrefix`) with self-contained single-file tarballs (linux-x64 + arm64).
  Install on the host + guests: extract, `sudo ./install.sh` (see `Deploy/README.md`). No agent
  release exists yet; the next push after 2026-07-10 publishes `agent-v0.1.0`.
- **Controller: PUBLISHED IMAGE (GHCR).** `release-controller.yml` builds `Deploy/controller/Dockerfile`
  and pushes `ghcr.io/matthewjenner/servercenter-controller:<version>` + `:latest` on push (version-gated
  on `VersionPrefix`, tag `controller-v<version>`). On the hypervisor, copy JUST
  `Deploy/controller/docker-compose.yml` + a `templates/` dir (NO source, NO SDK) and run
  `docker compose pull && docker compose up -d`. First time, set the GHCR package visibility to public
  in GitHub -> Packages (public repo), or `docker login ghcr.io` on the hypervisor. Program binds
  `ListenAnyIP` so the container is reachable from remote agents.
- **UI: install the Velopack release** (`ui-v<version>` on GitHub Releases) on any Windows machine - it
  self-updates from later releases. Dev still runs from source (`Scripts/run.sh ui`); Velopack is a
  no-op in dev, so the update banner appears but Install is disabled (the app isn't "installed").
  Release pipeline: `release-ui.yml` publishes a self-contained win-x64 build packed with `vpk pack`.

**Turnkey node zero:** the agent tarball also bundles the controller compose, so on the hypervisor
`sudo ./install.sh --with-controller` stands up the controller container (pulling the published
image), wires this host's agent to it (`http://127.0.0.1:5080`, `NODE_KIND=host`), and starts -
one command, nothing copied from a workstation. If a controller is already running it is left as-is
and only the agent installs. Guests use `sudo ./install.sh --controller <host-or-url>` (bare IP ->
`http://<ip>:5080`; prompts if omitted); the node id defaults to the hostname.

**Auto-update:** `install.sh` also installs update timers - agents pull newer bundles from the
controller (`/agent/version` + `/agent/bundle/{rid}`, baked into the controller image), and node
zero's controller does `docker compose pull && up -d`. So after the first install, `0.1.x -> 0.1.y`
is hands-off. Cadence is a dev value (~5 min) today. See `Docs/build-and-update.md` 2.2/2.3.

So for end-to-end testing: on the hypervisor run `install.sh --with-controller` (controller + host
agent in one shot); on each guest install the AGENT from its release; run the UI from source. See
`Docs/linux-smoke-runbook.md` for the ordered pass, including its Known gaps (no bootstrap-token mint
endpoint yet -> plaintext for now; no store endpoints for descriptors/recipes/instances -> sqlite3
seeding for the P5/P7 steps).
