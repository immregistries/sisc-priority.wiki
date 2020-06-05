[TC 1.3](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%201.3)
## Description
Mastodon Johnson, aged 20 years, is deployed in the field and a military mobile clinic is administering a historical Influenza vaccination as part of a Tier 1 campaign for a seasonal Influenza pandemic. The clinic reports the administration of the vaccination to the immunization registry.

## Data
* patient: Mastodon Johnson
* patient phone: 662-455-9522
* vaccination: CVX 135
* Pandemic: Pandemic 2020 - Influenza
* Population Group: Deployed & mission essential personnel
* Tier: Tier 1
* Determination Date: 06/04/2020
## Expectations for Submitter
* Submitter can transmit a VXU with this information and process the ACK returned.
## Expectations for Receiver
* IIS can receive the vaccination request and does not reject vaccination data because it contains priority group information.
* IIS can store tier and/or population group information as it matches with configured pandemic information in their system.

## Example HL7 Messages

[Example #3](../blob/master/test%20cases/test%20case%20tc%201.3)