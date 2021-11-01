# Getting started

This process is considered the goal of any organisation.  This extends on continuous delivery to add immediate deployment to production so that the users may reap immediate benefits.  Ideally this would be a fully automated process with no human interaction.  Any failures raised in the previous two stages would prevent the deployment from initiating.

Once the packages are released into production, a series of automated smoke tests would validate the delivery.  The **release strategy** employed would determine how any failures are managed.  e.g. automate rollback, notify operator
