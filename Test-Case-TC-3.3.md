## Negative Test Case

VXU with immuniztion and pandemic. Missing population group and tier.

## Description

Adam Choe, a 20 year old male public health worker, is administered an Influenza vaccination as part of a public health campaign for a seasonal Influenza pandemic. The clinic reports the administration of the vaccination and identifies the pandemic but omits the priority group.

## Data

* patient: James Good
* patient phone: 406-555-6531
* vaccination: Influenza, high dose seasonal
* Pandemic: Pandemic 2020 - Influenza
* Determination Date: 05/24/2020

## Expectations for Submitter

* Submitter can transmit a VXU with this information and process the ACK returned. 

## Expectations for Receiver

* IIS can receive the vaccination request and does not reject vaccination data. 

* IIS can return an error for missing population group and tier. 

## Example HL7 Messages
[Example #1](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%203.3.txt)