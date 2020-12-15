This assumes a well-defined User Story [(reference)](https://18f.gsa.gov/2015/04/24/agile-developments-secret-weapon-transparency/).
Stories are tracked in Trello.

* feature implemented
* automated test/spec written that exercises the behavior described in the [Acceptance Criteria]() of a [User Story]()
* push the code to a `feature-branch` when WIP
* push the code to `develop` when ready to deploy for Acceptance on Staging
* Story card moved to `👀 Review/Acceptance` in Trello
* After Story Acceptance, the Story card is moved to `🚢 Deploy to Production` in Trello
* feature noted in RELEASE NOTES
* system changes are reflected in [system documentation & Diagrams](https://github.com/GSA/touchpoints/tree/master/docs)
* migration steps documented in the main description of the Pull Request
* push the code to `master` when ready to deploy to Demo
* push the code to `production` when ready to deploy to Production
* Story card moved to `☑️ Done` in Trello

### Related Processes

* [Deployment](https://github.com/GSA/touchpoints/blob/master/docs/DEPLOYMENT.md)
* Communication - [Release notes](https://github.com/GSA/touchpoints/wiki/Operations)
