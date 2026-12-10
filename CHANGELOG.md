# Changelog

## Unreleased

- fix: texts quote values and labels with double quotes instead of single quotes
- fix: sentence case for all user-visible labels, following the [wording guide](https://github.com/steadybit/extension-kit/blob/main/docs/wording.md)

## v1.0.32

- chore(deps): bump alpine from 3.24 to 3.25
- chore(deps): bump extension-kit to v1.13.1 and discovery-kit SDK to v1.5.1
- chore(deps): update action_kit_sdk to v1.4.3 and discovery_kit_sdk to v1.5.2
- chore(deps): update discovery_kit_sdk to v1.5.3
- chore(deps): update discovery_kit_sdk to v1.6.0
- chore: poll the jenkins build directly once it started
- chore: stop passing the unused token to ghcr-cleanup (#61)
- fix: checks on long-running builds no longer end with an error; a started build is polled directly
- fix: targets no longer disappear while the extension runs its first discovery after a restart. Until that discovery has finished, the extension tells the agent that it is not ready yet instead of reporting no targets, and the agent keeps the targets it already had. Needs [agent 2.5.1](https://changelog.steadybit.com/#agent-2.5.1) or later.

## v1.0.31

- chore(deps): bump github.com/KimMachineGun/automemlimit
- chore(deps): bump github.com/steadybit/extension-kit
- chore(deps): bump the steadybit group with 2 updates
- chore: remove invalid artifacthub.io/images annotation
- ci: CLA check with a GitHub App token (#54)
- ci: restart test environments without the deployer token (#59)
- ci: stop passing unused secrets to the shared workflow (#58)

## v1.0.30

- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_sdk

## v1.0.29

- chore(deps): bump golang.org/x/net to v0.62.0

## v1.0.28

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_api/v2

## v1.0.27

- chore(deps): bump github.com/KimMachineGun/automemlimit
- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- chore(deps): bump github.com/steadybit/extension-kit

## v1.0.26

- chore(deps): bump golang.org/x/net to v0.61.0

## v1.0.25

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test

## v1.0.24

- Add OpenTelemetry tracing support
- Refuse to start when a required parameter is set but empty
- Update dependencies

## v1.0.23

- chore(deps): bump github.com/KimMachineGun/automemlimit from 0.7.5 to 1.0.0

## v1.0.22

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test

## v1.0.21

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_test
- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_test
- chore(deps): bump github.com/stretchr/testify from 1.12.0 to 1.12.1
- chore(deps): bump golang from 1.26-alpine to 1.27-alpine

## v1.0.20

- chore(deps): bump github.com/stretchr/testify from 1.11.1 to 1.12.0
- chore(deps): bump steadybit kits and drop Go patch pin (#38)
- chore(deps): bump steadybit kits and drop Go patch pin (#39)

## v1.0.19

- feat: support filtering targets out of discovery

## v1.0.18

- chore(deps): update dependencies

## v1.0.17

- ci: skip build on .trivyignore.yml-only changes [skip ci]

## v1.0.16

- chore(deps): bump github.com/steadybit/action-kit/go/action_kit_sdk
- chore(deps): bump github.com/steadybit/discovery-kit/go/discovery_kit_sdk
- chore(deps): bump github.com/steadybit/extension-kit
- chore(deps): bump go to 1.26.5 (#35)
- chore: add Claude Code workflows (#31)
- chore: silence SonarQube finding on secrets: inherit in Claude workflows
- refactor: register extension index via exthttp.RegisterRevisionedHandler (#36)

## v1.0.15


## v1.0.14

- chore(deps): bump alpine from 3.23 to 3.24
- chore(deps): bump golang.org/x/net to v0.55.0 (CVE-2026-39821) (#27)

## v1.0.13

- Maintenance release

## v1.0.12

- chore: update to go 1.26.4
- feat: add weekly auto patch-release workflow

## v1.0.11

- Support discovery group attribute via `STEADYBIT_EXTENSION_DISCOVERY_GROUP` env var (or `discovery.group` Helm value) — when set, the extension adds `steadybit.group=<value>` to every discovered target
- Update dependencies

## v1.0.10

- Bump Go to 1.26.3
- Update dependencies

## v1.0.9

- Bump Go to 1.25.9
- Support if-none-match for the extension list endpoint
- Update dependencies

## v1.0.8

- feat(chart): split image.name into image.registry + image.name
- Support global.priorityClassName
- Update alpine packages in Docker image to address CVEs
- Update dependencies

## v1.0.7

- Update dependencies

## v1.0.6

- Update dependencies

## v1.0.5

- Update dependencies

## v1.0.4

- Updated dependencies

## v1.0.3

- Fix Job Start timeout

## v1.0.2

 - Added a Job Start timeout

## v1.0.1

 - Add support for self-signed certificates
 - Update dependencies

## v1.0.0

 - Initial release
