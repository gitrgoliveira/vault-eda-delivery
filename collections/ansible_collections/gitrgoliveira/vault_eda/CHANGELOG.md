# This Source Code Form is subject to the terms of the Mozilla Public License, v. 2.0.
# If a copy of the MPL was not distributed with this file, You can obtain one at https://mozilla.org/MPL/2.0/.
# Changelog

All notable changes to this collection will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.9] - 2026-12-15

### Changed

- CI: keep the Galaxy API key in a protected `release` environment, and add a workflow-guard check that flags pull requests changing workflow files. No change to the collection content.

## [0.1.8] - 2026-12-10

### Changed

- Updated ansible from 14.6.0 to 14.7.0, black from 26.10.1 to 26.12.0, cryptography from 50.0.2 to 51.0.1, filelock from 4.3.2 to 4.4.2, idna from 3.20 to 3.21, platformdirs from 4.14.9 to 4.14.10, psycopg and psycopg-binary from 3.3.9 to 3.3.10 and wcmatch from 12.0.4 to 13.0 in requirements.txt.

## [0.1.7] - 2026-12-01

### Changed

- Updated ansible-core from 2.21.6 to 2.21.7, filelock from 4.3.1 to 4.3.2 and platformdirs from 4.14.8 to 4.14.9 in requirements.txt.

## [0.1.6] - 2026-11-26

### Changed

- Refreshed requirements.txt, including ansible 13.6.0 to 14.6.0, ansible-core 2.20.11 to 2.21.6, ansible-rulebook 1.2.2 to 1.3.2, aiohttp 3.14.4 to 3.14.5 and cryptography 50.0.0 to 50.0.2.
- Updated wcmatch from 10.1 to 12.0.4. Version 10.1 is affected by a ReDoS advisory.
- Compiled requirements.txt with Python 3.12 to match CI.

## [0.1.5] - 2026-11-10

### Changed

- Updated aiohttp from 3.13.5 to 3.14.4 for security fixes.
- Updated cryptography from 48.0.0 to 50.0.0, ansible-core from 2.20.5 to 2.20.11, and idna, filelock, multidict, yarl and black to their latest releases.

## [0.1.4] - 2026-05-07

### Changed

- Updated cryptography dependency from 46.0.5 to 46.0.7 for latest security fixes.
- Updated aiohttp dependency from 3.13.3 to 3.13.4 for bug fixes and improvements.
- Refreshed requirements.txt with latest compatible dependency versions.

## [0.1.3] - 2026-03-17

### Added

- Added unit testing framework and configurations; implemented unit tests for vault_events module.
- Added additional context to README files with HashiCorp resource link for agentless Vault secret automation.

### Changed

- Updated workflows and documentation for Python 3.12 and Ansible 2.20.3 compatibility; adjusted requirements and error messages.
- Updated requirements for ansible-rulebook and related dependencies; bumped versions for compatibility including cryptography (46.0.5) and black (26.3.1).
- Enhanced Makefile with Python installation and version check.
- Refactored event metadata access in README and vault_events documentation.
- Updated aiohttp dependency from 3.12.15 to 3.13.3 for latest security fixes and performance improvements.
- Updated filelock dependency from 3.19.1 to 3.20.2 and added as explicit dependency in requirements.in.
- Enhanced Makefile with Java and Maven management targets for improved developer experience.
- Added `install-java` target to install OpenJDK and Maven via Homebrew with proper system linking.
- Added `check-java` target to verify Java and Maven installation with version output.
- Improved `setup-env` target with prerequisite checks for Java and Maven, including clear error messages.
- Enhanced `compile-deps` target with isolated temporary virtual environment and automatic cleanup.
- Updated `clean` target to remove all virtual environment variations including temporary build environments.
- Expanded .gitignore with comprehensive patterns for virtual environment folders and Python cache files.

### Fixed

- Resolved dependency compilation issues by ensuring Java and Maven are installed before building jpy package.
- Fixed setup-env failures by adding prerequisite checks and helpful error messages guiding users to install-java target.

## [0.1.2] - 2025-12-12

### Changed

- Upgraded ansible dependency from 12.0.0 to 12.2.0.
- Reorganized rulebook files into dedicated `rulebooks/` directory for improved project structure.
- Enhanced HCP Vault rulebook with comprehensive documentation header explaining event patterns and WebSocket connection behavior.
- Clarified vault-eda-rulebook documentation to explicitly reference "HashiCorp Vault Enterprise".

### Documentation

- Improved rulebook documentation with clearer context about supported event types (`kv-v1/*`, `kv-v2/*`, `database/*`).
- Added detailed header comments to HCP Vault rulebook explaining WebSocket connection handling.

## [0.1.1] - 2025-09-25

### Documentation

- Enhanced README files with improved clarity and better path references for new directory structure.
- Updated release request template to use v0.1.0 as example version.
- Improved event handling rules and examples in documentation for better clarity.
- Refined HCP Vault rulebook configuration with specific KV event paths instead of wildcards.
- Enhanced plugin documentation with clearer examples and usage patterns.

### Changed

- Modified HCP Vault rulebook to specify targeted event paths (`kv-v2/data-write`, `kv-v2/data-patch`, `kv-v2/data-delete`) for more efficient event monitoring.
- Updated .gitignore to exclude instruction files for cleaner repository structure.

## [0.1.0] - 2025-09-24

### Added

- **Test automation script** (`scripts/test-examples.sh`) for systematically verifying all vault_eda examples by running them as background processes and generating appropriate test events.
- **Server-side event filtering** using go-bexpr boolean expressions.
- New `filter_expression` parameter for the `vault_events` plugin.
- Support for filtering events by metadata fields:
  - `data_path` - Path where data operation occurred
  - `operation` - Operation type (read, write, patch, delete)
  - `path` - Full Vault path
  - `modified` - Timestamp of modification
  - `vault_index` - Vault's internal index value
  - `plugin_info.plugin` - Plugin type (kv, database, etc.)
  - `plugin_info.mount_path` - Plugin mount path
- Filter expression syntax examples:
  - Basic equality: `data_path == "secret/prod/database"`
  - Boolean logic: `data_path == "secret/prod" and operation != "read"`
  - Pattern matching: `data_path matches "^secret/prod/.*"`
  - Complex combinations: `(data_path matches "^secret/prod/.*" and operation != "read") or plugin_info.plugin == "database"`
- New example files demonstrating enhanced filtering capabilities:
  - `enhanced-filtering.yml` with advanced filtering techniques
  - `filter-monitoring.yml` with practical filter expression examples
- HCP Vault specific rulebook (`hcp-vault-rulebook.yaml`) for cloud-specific event monitoring scenarios.

### Changed

- **Breaking**: Filter expressions are applied server-side, reducing client bandwidth.
- URL construction now includes filter query parameter when `filter_expression` is provided.
- All WebSocket connections use the same filter expression when multiple event paths are specified.
- Enhanced plugin code structure for improved clarity and consistency.
- Updated build system with new Makefile targets including `compile-deps`.
- Improved dependency management with ansible-lint integration.

### Documentation

- Added comprehensive filter expression section to `docs/vault_events.md`.
- Enhanced README files with server-side filtering examples and usage patterns.
- Updated plugin documentation with filter parameter details and examples.
- Added practical production monitoring examples using filters.
- Improved documentation consistency and wording across all files.

## [0.0.1] - 2025-09-19

### Added

- Initial release of the Vault Event-Driven Automation collection for agentless secret rotation.
- `vault_events` event source plugin for real-time Vault event monitoring.
- WebSocket connection to Vault's `/v1/sys/events/subscribe` endpoint.
- Support for officially supported event types (see [HashiCorp Vault Event Types](https://developer.hashicorp.com/vault/docs/concepts/events#event-types)):
  - KV v2 operations (`kv-v2/*`).
  - KV v1 operations (`kv-v1/*`).
  - Database credential events (`database/*`).
- Configuration options:
  - Environment variable support.
  - SSL/TLS configuration with verification options.
  - Custom HTTP headers support.
  - Vault namespace support.
  - Configurable reconnection with exponential backoff.
  - Adjustable WebSocket ping intervals.
- Auto-reconnection logic with exponential backoff for resilient connections.
- Detailed logging and debugging capabilities.
- Complete documentation with usage examples and ACL requirements.
- Mozilla Public License 2.0 (MPL-2.0) licensing.

### Requirements

- **HashiCorp Vault Enterprise 1.13+** or **HCP Vault Dedicated** (Community Edition not supported).
- Vault ACL policies for event subscription and secret access.
- Python 3.7+ with websockets >= 10.0.
- ansible-core >= 2.14 and ansible-rulebook >= 1.0.0.

### Documentation

- Enterprise requirements and limitations documented.
- Vault ACL policy examples for event subscription and secret rotation.
- Plugin parameter documentation with examples.
- Troubleshooting guide for Enterprise-specific issues.
- Environment variable configuration guide.
- Event type reference for all supported Vault Enterprise events.

### Security Notes

- ACL policies required for both event subscription (`sys/events/subscribe/*`) and secret access.
- Support for secure token-based authentication with namespace isolation.