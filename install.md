# Install dcc-mcp-liquigen

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/dcc-buddy-liquigen-icon-dark.svg">
  <img align="right" src="docs/assets/dcc-buddy-liquigen-icon.svg" width="32" height="32" alt="">
</picture>

Install the official `dccmcp` CLI from the
[CLI release repository](https://github.com/dcc-mcp/dcc-mcp-cli). It is the
standard discovery, skill-loading and call surface; `dcc-mcp-cli` remains only
the compatibility alias for existing automation. Review the installer before
running it, then confirm the executable:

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

Windows users can also use `winget install --id DccMcp.DccMcpCli --exact`;
macOS users can use `brew tap dcc-mcp/tap && brew install dccmcp`.

The bundled catalog in CLI v0.23.3 includes LiquiGen but pins its 0.1.0 wheel,
which differs from PyPI 0.3.0. `dccmcp install --dcc-type liquigen` creates an
installation plan; review the selected catalog and version before executing it.
Catalog contents can differ across CLI versions or configured sources.

The alpha adapter is published on [PyPI](https://pypi.org/project/dcc-mcp-liquigen/).
Version 0.3.0 provides a wheel and source distribution and requires Python 3.9
or newer. Install the package with:

```powershell
vx uv tool install dcc-mcp-liquigen
```

For local source evaluation only, clone the repository and run:

```powershell
vx setup
vx uv tool install .
```

The 0.3.0 wheel includes the `liquigen-project` skill, not the repository-root
Unreal receiver skills or native bridge binaries. See [distribution](docs/distribution.md)
for the separate source and local bundle contents.

LiquiGen is a separate application and is never installed or redistributed by
this package. Use an existing licensed installation and pass the exact
`LiquiGen.exe` path, PID, and native window handle when launching the adapter.

After binding a running instance, use `dccmcp list`, `search --dcc-type liquigen`,
`load-skill`, `describe` and `call` to discover, load and invoke tools. The
source-install commands above are a host-side bootstrap for a prepared checkout;
they do not install a desktop integration or imply a managed installation.
