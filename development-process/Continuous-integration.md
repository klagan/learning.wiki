# Getting started

This is the process by which on commit, the changes are tested against automated test scripts to verify the accuracy of the change against a specification.

The end result would be confidence that the change matches specification.

## Packaging

### Stages

- Development
- Private preview (alpha)
  - nda
  - high level clients normally have access
- Public preview (beta)
  - customers may test and play with the service
  - customers offer feedback
  - no sla
  - out of support
  - limited region availability
  - limited functionality
  - pricing changes
  - direction changes
  - portal previews: e.g. *"https://preview.portal.azure.com"*
- General availability (ga)
  - microsoft keep improving features as preview

### [SemVer](https://semver.org)