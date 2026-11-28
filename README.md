# YTMusicUltimate

An upstream fork of the YouTube Music iOS tweak maintained by **Ginsu and Dayanch96**. This repository is a build/customization fork, separate from the data engineering and AI/ML projects on this account.

| | |
| --- | --- |
| Upstream | [dayanch96/YTMusicUltimate](https://github.com/dayanch96/YTMusicUltimate) |
| Original authors | Ginsu and Dayanch96 |
| Build tooling | Theos, Make, Objective-C/Logos, GitHub Actions |
| License | [GNU GPL v3](LICENSE) |

This fork's presence does not imply authorship of the upstream implementation. See the repository history for the provenance of individual changes.

<p align="center">
  <img src="https://user-images.githubusercontent.com/38832025/235781424-06d81647-b3db-4d9b-94dc-cd65cdf09145.png" alt="YTMusicUltimate interface preview" />
</p>

## Build and release

The repository includes a [GitHub Actions workflow](.github/workflows/main.yml) and a [Makefile](Makefile). Consult the upstream project's current documentation for supported app versions and distribution details.

For a local Theos setup, run one of these commands from the repository root:

```sh
# Rootful package
make clean package

# Rootless package
make clean package ROOTLESS=1

# Build for sideloading/injection
make clean package SIDELOADING=1
```

The current Makefile targets arm64 and an iOS SDK/toolchain. These commands are documented build entry points, not a claim that a build was run during this documentation update.

The Actions workflow may require an app package supplied by the operator. Use only software and packages you are authorized to use; no app binary is supplied by this README. Preserve upstream license and attribution when distributing derivative builds.

## Repository map

| Path | Purpose |
| --- | --- |
| `Source/` | Tweak implementation |
| `Resources/`, `layout/` | Assets and package layout |
| `Makefile`, `control` | Build and package metadata |
| `.github/workflows/` | Automated build workflow |

## Troubleshooting

Check the first failing step in the Actions log, confirm the required input and toolchain, and compare against the upstream instructions. A successful workflow is not proof that every app version or device is compatible.

Made by Ginsu and Dayanch96; upstream attribution and the existing license are retained.
