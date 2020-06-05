## Negative Test Case

VXU with immunization is sent with population group and tier. The pandemic is omitted.

## Description

June Sun, a 30 year old woman who lives with an infant, is administering an Influenza vaccination as part of a Tier 2 campaign for a seasonal Influenza pandemic. The clinic reports the administration of the vaccination with the patient's population group and tier to the immunization registry but fails to identify the pandemic. 

## Data

* patient: June Sun
* patient phone: 406-555-3741
* vaccination: Influenza, high dose seasonal
* Population Group: Household contacts of infants
* Tier: Tier 2
* Determination Date: 05/24/2020

## Expectations for Submitter

* Submitter can transmit a VXU with this information and process the ACK returned. 

## Expectations for Receiver

* IIS can receive the vaccination request and does not reject vaccination data. 

* IIS can return an error for missing pandemic information when population group and tier are reported. 

## Example HL7 Messages

[Example #1](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%203.1.txt)