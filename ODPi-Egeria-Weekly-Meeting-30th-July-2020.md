# ODPi Egeria Weekly Meeting - 30th July 2020

## Attendees
* Mandy Chessell
* Nigel Jones
* Chris Replogle
* David Radley
* Billy Bittles

## Agenda
* Conclude discussion on allowable instance provenance types and encoding that in the TypeDefs:
  * See [https://github.com/odpi/egeria/issues/3361](https://github.com/odpi/egeria/issues/3361)
* Discussion on the relative merits of Gradle verses Maven.  Nigel has a trial Gradle build running for each pull request.
* AOB
   * Next week we will look at Nigel's proposal for the Distribution Assembly
   * Following week - talk about Egeria deployment options.  Use of operators for Kubernetes

## Notes/Actions
* Agreed to go with option 1 (boolean) and the fix involves changes to the TypeDef, selected types (assets, schemas and associated relationships), the addExternalXX() and rehomeXX() methods on the OMRSRepositoryConnector.  There should also be new conformance tests.