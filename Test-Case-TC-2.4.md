# Test Case
Patient priority status is evaluated – Contraindication also noted

# Description
While preparing for an upcoming vaccination event, a large pharmacy chain receives had their staff fill out assessment forms. It was discovered that during this time, one of their pharmacists Mary Smith was allergic to eggs. The pharmacy chain records this information into their system which interfaces with the IIS.

# Data
pat* ient: Mary Smith
* patient phone: 662-455-8888
* Pandemic: Pandemic 2020 - COVID
* Population Group: Pharmacists & pharmacy technicians
* Tier: Tier 1
* Determination Date: 06/05/2020

# Expectations for Submitter
Submitter can transmit a VXU with this information and process the ACK returned.

# Expectations for Receiver
IIS can receive the patient request and does not reject the data because it contains priority group and tier information. 

# Example 

[Example A](../blob/master/test%20cases/tc2.4a.hl7.txt)