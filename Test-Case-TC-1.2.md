[TC 1.2](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%201.2)
## Description
Kevin Clever, aged 24 years, is deployed in the field and a military mobile clinic is administering an Influenza vaccination as part of a Tier 1 campaign for a seasonal Influenza pandemic. The clinic reports the administration of the vaccination to the immunization registry where the flu inventory IS NOT deducted.

## Data
* patient: Kevin Clever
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

[Example #2](../blob/master/test%20cases/test%20case%20tc%201.2)