Process
-------
### Feature Development
 - Features should be developed in *feature branches* branched from the integration branch.
 - When a feature is complete, a pull request should be opened from the feature branch onto integration.
 - If all CI tests pass, this pull request is accepted.
 - These changes are deployed to the QA server at [test.saladbowl.xyz](https://test.saladbowl.xyz).
 - When a set of changes has been thoroughly tested on the QA server (a game has been played), *integration* will be merged to *master*. This code will then be deployed to [saladbowl.xyz](https://saladbowl.xyz).

