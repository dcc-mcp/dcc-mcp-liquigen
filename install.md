# Install dcc-mcp-liquigen

The alpha adapter is published on [PyPI](https://pypi.org/project/dcc-mcp-liquigen/).
Version 0.3.0 provides a wheel and source distribution and requires Python 3.9
or newer. Install the package with:

```powershell
vx uv tool install dcc-mcp-liquigen
```

For local source evaluation, clone the repository and run:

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

The bundled catalog in CLI v0.23.3 includes LiquiGen but pins its 0.1.0 wheel,
which differs from PyPI 0.3.0. `dccmcp install --dcc-type liquigen` creates an
installation plan; review the selected catalog and version before executing it.
Catalog contents can differ across CLI versions or configured sources.
