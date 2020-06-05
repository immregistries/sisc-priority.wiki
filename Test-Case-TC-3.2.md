## Negative Test Case

VXU with immunization missing effective date for the pandemic

## Description

James Good, a healthy 20 year old man, is administered an Influenza vaccination as part of a public health campaign for a seasonal Influenza pandemic. The clinic reports the administration of the vaccination with the patient's population group but omits the effective date of the pandemic.

## Data

* patient: James Good
* patient phone: 406-555-6531
* vaccination: Influenza, high dose seasonal
* Pandemic: Pandemic 2020 - Influenza
* Population Group: Healthy adults 19-64 years old
* Tier: Tier 2
* Determination Date: 05/24/2020

## Expectations for Submitter

* Submitter can transmit a VXU with this information and process the ACK returned. 

## Expectations for Receiver

* IIS can receive the vaccination request and does not reject vaccination data. 

* IIS can return an error for missing pandemic effective date. 

## Example HL7 Messages

[Example #1](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%203.2.txt)