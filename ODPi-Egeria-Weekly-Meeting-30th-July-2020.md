# ODPi Egeria Weekly Meeting - 30th July 2020

## Attendees
* Mandy Chessell
* Nigel jones
* Chris Replogle
* David Radley
* Billy Bittles

## Agenda
* Conclude discussion on allowable instance provenance types and encoding that in the TypeDefs:
  * See [https://github.com/odpi/egeria/issues/3361](https://github.com/odpi/egeria/issues/3361)
* AOB

## Notes/Actions
* Agreed to go with option 1 (boolean) and the fix involves changes to the TypeDef, selected types (assets, schemas and associated relationships), the addExternalXX() and rehomeXX() methods on the OMRSRepositoryConnector.  There should also be new conformance tests.