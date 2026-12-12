# DCC Buddy for LiquiGen

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-buddy-liquigen-dark.svg">
    <img src="docs/assets/dcc-buddy-liquigen.svg" alt="DCC Buddy for LiquiGen" width="600">
  </picture>
</p>

Unofficial DCC Buddy adapter for LiquiGen. Inspect and edit project graphs,
execute supported host commands, and validate exported assets.

<!-- dcc-mcp-coverage-pointer:start -->
<!-- Generated from dcc-mcp-catalog.yml by scripts/generate_adapter_pointer.py in dcc-mcp/dcc-mcp-core. Do not edit by hand. -->
## Part of the DCC Buddy host matrix

**dcc-mcp-liquigen** — LiquiGen adapter with typed node-graph inspection, simulation
controls, VAT export, and Unreal Engine handoff.

It is one of **49 host adapters** in the DCC Buddy catalog. Every adapter speaks the
same MCP protocol and builds on the same core runtime contract; each one exposes the
tools its own host needs on top of that.

- [All host adapters and install metadata](https://dcc-mcp.github.io/ecosystem)
- [Host matrix on the core README](https://github.com/dcc-mcp/dcc-mcp-core#readme)
- [Showcase](https://dcc-mcp.github.io/showcase)

This block is generated from the catalog entry in
[`dcc-mcp-catalog.yml`](https://github.com/dcc-mcp/dcc-mcp-core/blob/main/dcc-mcp-catalog.yml).
Re-run the generator after changing the catalog.
<!-- dcc-mcp-coverage-pointer:end -->

## Capabilities

- Discover installed presets and node schemas.
- Inspect nodes, parameters, animation and connections.
- Apply validated graph transactions to a new project file.
- Open projects and run bounded playback, save and export commands.
- Validate VAT, Alembic and image export bundles.

Host operations bind to one exact LiquiGen process and window. Graph writes
preserve the source file and validate the resulting document. Unsupported
interfaces return a compatibility error; this is not a vendor-supported SDK.

## Install and run

Install the official `dccmcp` CLI from the
[CLI repository](https://github.com/dcc-mcp/dcc-mcp-cli). It is the standard
install, discovery, skill-loading and tool-call surface; `dcc-mcp-cli` remains
only the compatibility alias for existing automation. Review the installer
before running it, then confirm the executable:

```sh
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
dccmcp --version
```

```powershell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
dccmcp --version
```

Package managers are also supported: `winget install --id DccMcp.DccMcpCli --exact`
on Windows and `brew tap dcc-mcp/tap && brew install dccmcp` on macOS. See the
CLI repository for release assets and platform details.

Install LiquiGen separately, then install the adapter wheel:

```powershell
uv tool install dcc-mcp-liquigen
```

`dccmcp install --dcc-type liquigen` creates an installation plan, but the
bundled catalog in CLI v0.23.3 pins the 0.1.0 wheel. Review the selected source
and version before executing that plan; [install.md](install.md) describes the
CLI-first setup and the limited source-install fallback.

Attach to a running LiquiGen instance:

```powershell
dcc-mcp-liquigen --pid <PID> --window-handle <HWND> `
  --executable <ABSOLUTE-LIQUIGEN-EXE> --version <VERSION> `
  --allowed-root <ABSOLUTE-WORKSPACE>
```

With a locally built native command bridge, the standalone launcher can start
LiquiGen and bind its window:

```powershell
dcc-mcp-liquigen-launch --executable <ABSOLUTE-LIQUIGEN-EXE> `
  --hook-dll <ABSOLUTE-HOOK-DLL> --allowed-root <ABSOLUTE-WORKSPACE>
```

`DCC_MCP_LIQUIGEN_COMMAND_HOOK_DLL` can also select the hook for an attached
instance. Pass the detected application version with `--version`, or set
`DCC_MCP_LIQUIGEN_VERSION`. The PyPI 0.3.0 wheel includes the
`liquigen-project` skill, but not the two repository-root Unreal receiver
skills or native bridge binaries. See
[distribution](docs/distribution.md) for source and local bundle contents.

With a bound LiquiGen instance, use `dccmcp list`, then `search`, `describe`
and `call` to discover and invoke tools. Load the packaged skill with
`dccmcp load-skill liquigen-project --dcc-type liquigen` when the CLI source
provides that entry; see the CLI catalog for the exact slug and version.
The optional `dcc-mcp-liquigen-menu` command provides an external companion menu
for a bound instance; it is not a native LiquiGen menu.

## Examples and development

- [Examples](examples/README.md): export preparation and Unreal receivers.
- [Automation contract](docs/automation-boundary.md).
- [Contributing](CONTRIBUTING.md): build and test instructions.
- [UI bridge contract](docs/semantic-ui-bridge.md).

```powershell
vx setup
vx just check
vx just build
```

## License

Adapter source is available under the [MIT License](LICENSE). LiquiGen is a
separate commercial product. Vendor software, presets, projects and licenses
are not included. This project is not affiliated with or endorsed by JangaFX.
