## [Unreleased]

## [0.8.0] - 14.12.2026

- Drop support for Ruby 3.2 and 3.3
- Adjust the gem to work with json >=3
- require `data_plane_api` greater than `0.3`

## [0.7.0] - 12.08.2026

- Add `-A` alias to `--no-asset-precompilation` CLI flag

## [0.6.0] - 11.05.2026

- Expose CLI arguments through `DeploymentStats#args`

## [0.5.0] - 24.04.2026

- Update `shale-builder`

## [0.4.0] - 13.02.2026

- Add `Capistrano::DataPlaneApi::Deploy::call!` method that returns the result of the deployment

## [0.3.1] - 15.10.2025

- Update `shale-builder`

## [0.3.0] - 09.09.2025

- Add `api_url` per HAProxy backend
- Add `--no-asset-precompilation` CLI flag

## [0.2.0] - 11.04.2025

- Update `data_plane_api` to `>= 0.2.0`
- Add the `-C`/`--check` flag to `bin/deploy`
- Rewrite YARD to sorbet (with inline RBS)

## [0.1.0] - 28.12.2022

- Initial release
