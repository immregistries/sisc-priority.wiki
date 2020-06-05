[TC 1.1](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%201.1)
## Description

Elise Wong, aged 37 years, is deployed in the field and and a military mobile clinic is administering an Influenza vaccination as part of a Tier 1 campaign for a seasonal Influenza pandemic. The clinic reports the administration of the vaccination to the immunization registry where the flu inventory will be deducted. 

## Data

* patient
* patient phone: 2000300
* vaccination
* Pandemic: Pandemic 2020 - Influenza
* Population Group: Deployed & mission essential personnel
* Tier: Tier 1
* Determination Date: 06/24/2020

## Expectations for Submitter

* Submitter can transmit a VXU with this information and process the ACK returned. 

## Expectations for Receiver

* IIS can receive the vaccination request and does not reject vaccination data because it contains priority group information. 

* IIS can store tier and/or population gropu information as it matches with configured pandemic information in their system. 

## Example HL7 Messages

[Example #1](../blob/master/test%20cases/test%20case%20tc%201.1)