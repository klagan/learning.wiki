# Getting started

The *build* stage encapsulates all activities involved in determining requirements, implementing the requirements and packaging the requirements.

## Continuous integration

This is the process by which on commit, the changes are tested against automated test scripts to verify the accuracy of the change against a specification.

The end result would be confidence that the change matches specification.

### Packaging

#### Stages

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

#### [SemVer](https://semver.org)

## Continuous delivery

This process extends continuous integration to preparing a release ready for deployment to a test environment.  This could be done manually or scheduled to deploy automatically on a fixed period e.g. every day, week, month

The deployment would be followed by automated tests e.g. integration, performance to prove the deployment quality.  

The end result would prove a package ready to be deployed to production.

## Continuous deployment

This process is considered the goal of any organisation.  This extends on continuous delivery to add immediate deployment to production so that the users may reap immediate benefits.  Ideally this would be a fully automated process with no human interaction.  Any failures raised in the previous two stages would prevent the deployment from initiating.

Once the packages are released into production, a series of automated smoke tests would validate the delivery.  The **release strategy** employed would determine how any failures are managed.  e.g. automate rollback, notify operator
