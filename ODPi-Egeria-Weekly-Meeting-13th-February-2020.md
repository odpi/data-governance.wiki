# ODPi Egeria Weekly Meeting - 13th February 2020

## Attendees
* Mandy Chessell
* John Mertic
* Ernie Ostic
* Lena Woolf
* David Radley
* Nigel Jones
* Graham Wallis
* Chris Replogle

## Agenda
* Egeria diagnostics - proposal for new Audit Log Framework (ALF)
  * Aim to support translated messages for both exception and audit log records.
  * This needs some code rework to delay formatting the message until in the target environment
  * ALF will be "tech preview" in 1.5.

## Actions and Notes
* Add placeholder values to the log record and exception so that they can be reapplied to the message text using a different language.