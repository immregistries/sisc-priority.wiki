# Test Case
Patient priority status is evaluated – Only tier determined

# Description
While preparing for an upcoming vaccination event, a large pharmacy chain receives information from the CDC on the priority groups that quality for Tier 1 vaccination. Michael Smith, aged 30 years, is a Pharmacist and falls into the Pharmacists & pharmacy technicians priority group. This priority group is now considered Tier 1. The pharmacy chain records this information into their system which interfaces with the IIS.

# Data
* patient: Michael Smith
* patient phone: 662-455-8888
* Tier: Tier 1
* Determination Date: 06/05/2020

# Expectations for Submitter
Submitter can transmit a VXU with this information and process the ACK returned.

# Expectations for Receiver
IIS can receive the patient request and does not reject the data because it contains priority group information. The IIS will update the existing patient record with the Tier information

# Example 

[Example A](../blob/master/test%20cases/tc2.3a.hl7.txt)

[Example B](../blob/master/test%20cases/tc2.3b.hl7.txt)