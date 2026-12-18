# DCC LookDev

Cross-DCC workflow skills for repeatable PBR presentation and review.

The first package, `lookdev-turntable`, builds a fixed calibration stage with a
camera-facing lower-left reference group, visible HDRI environment, measured
ColorChecker, three reference spheres, and one verified 12-second sequence:
rotating subject under fixed lighting, then fixed subject under rotating lighting.

The built-in reference kit also describes an 18% gray sphere, 80% diffuse-white
sphere, chrome sphere, a license-safe digital chart, and nine CC0 HDRI presets.
Large HDR files are downloaded on demand rather than committed to this repository.

The `TT` intent exposes typed HDR recommendations for insect/macro,
character/creature, hard-surface/product, glass/translucent, vegetation, and
environment assets. Every recommendation remains explicitly overridable and
uses neutral PBR validation rules.

The package contains workflow contracts only. It reuses typed tools supplied by
the active DCC adapter and does not bundle third-party charts, HDRIs, or models.

Encoded review media is validated after decode. A technical chart must remain
stable within `2/255` over time and within `4/255` of its display-encoded source.
GIF-style indexed outputs use one sequence palette with reserved chart/reference
entries and no dithering. These display-code checks remain separate from
scene-linear material and 18% gray-sphere measurements.

## Install

`dccmcp` is the primary control path for shell-capable agents. `dcc-mcp-cli`
remains a compatibility entry point for existing scripts. If `dccmcp` is
missing, install an official release from the `dcc-mcp/dcc-mcp-cli`
repository. Download the installer, review it, and only then run it:

```bash
# Linux/macOS
curl -fL https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.sh -o install-cli.sh
cat install-cli.sh
sh ./install-cli.sh
```

```powershell
# Windows PowerShell
Invoke-WebRequest https://raw.githubusercontent.com/dcc-mcp/dcc-mcp-cli/main/scripts/install-cli.ps1 -OutFile .\install-cli.ps1
Get-Content -Raw .\install-cli.ps1
& .\install-cli.ps1
```

The installer creates the `dccmcp` command and the `dcc-mcp-cli` compatibility
alias. It does not make them available in the current shell: on Linux/macOS,
add the installer's reported directory to `PATH`; on Windows, open a new
terminal so the updated user `PATH` takes effect. Confirm with `dccmcp --version`
before continuing.

Keep the CLI current with `dccmcp update` (or the explicit `dccmcp update check`
and `dccmcp update apply` forms). Agents must ask the user before downloading
or staging an update. Until the user approves an update, pass the global
`--no-update-maintenance` flag on every `dccmcp` invocation so that no update
is downloaded or staged implicitly; this also applies to the marketplace
commands below when `DCC_MCP_CLI_AUTO_UPDATE` is enabled.

Install the skill package for the active DCC host (add `--no-update-maintenance`
until any update is approved):

```bash
dccmcp marketplace inspect dcc-lookdev-turntable --no-update-maintenance
dccmcp marketplace install dcc-lookdev-turntable --dcc <host> --no-update-maintenance
dccmcp load-skill lookdev-turntable --dcc-type <host> --no-update-maintenance
```

Supported `<host>` values include `maya`, `blender`, `houdini`, `3dsmax`, and
`unreal`. Omit `--dcc` to install the shared entry for a multi-host package.
Use `dccmcp list` to select a live instance before calling a skill tool.

## Validate

```powershell
python -c "from dcc_mcp_core import validate_skill; r=validate_skill('skill/lookdev-turntable'); print(r); raise SystemExit(1 if r.has_errors else 0)"
```

## License

MIT-0. Referenced or user-supplied assets retain their own licenses.
