# What is deployment?

`Deployment` is how we deliver - or **move** - the solution to an environment

Example of environments would be:

- **Development**
- **Integration**
  - the new code is combined and validated that it works with existing code
- **Test**
  - both functional and non-functional tests are run
- **Staging**
  - test the solution using real data
- **Production**
  - where the software is made available to users.

Examples of a deployment technique would be:

- Canary
- Blue/Green
- Dark launch

This area involves the packaging medium and therefore the tools available along with the advantages and disadvantages.

A `release` is the **process** of making the solution **available** to the audience.

## Release model

Microsoft release new services with the following model:

- **development**

- **private preview (alpha)**
  - nda
  - high level clients normally have access

- **public preview (beta)**
  - customers may test and play with the service
  - customers offer feedback
  - no sla
  - out of support
  - limited region availability
  - limited functionality
  - pricing changes
  - direction changes
  - portal previews: e.g. `https://preview.portal.azure.com`
  
- **general availability (ga)**
  - microsoft keep improving features as preview

## Resiliency

e.g. If there is latency or issues talking to our integrated storage, the app is failed over to a secondary storage account.
We **don't** explicitly call out how the infrastructure is configured but there are mechanisms in place to help provide *resiliency*.

Even with these mechanisms, for true availability taking in the context of possible regional issues, it's recommended to deploy to at least two regions.

Recommendations:

1. At least two instances per app service plan.
2. Geo-replication using two regions.

[source](https://social.msdn.microsoft.com/Forums/en-US/a16a3dfc-88ac-4b7b-8d0a-685227f8b74b/app-service-plan-and-availability-zones)

<<<<<<< HEAD
![resiliency](.images/resilience.png)
=======
<img src="../.images/resilience.png" alt="resilience" width="600"/>

![kam](../.images/resilience.png)

[[../.images/resilience.png]]
>>>>>>> c01f1721088515eecede18bfef6c47fcf3628742
