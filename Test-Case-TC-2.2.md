# Test Case
Patient priority status is evaluated – Only population group determined

# Description
A large pharmacy chain is categorizing their employees in order to prepare vaccine allocations for an upcoming vaccination event. Michael Smith, aged 30 years, is a Pharmacist and falls into the Pharmacists & pharmacy technicians priority group. The pharmacy chain records this information into their system which interfaces with the IIS.

# Data
* patient: Michael Smith
* patient phone: 662-455-8888
* Population Pharmacists & pharmacy technicians
* Determination Date: 06/05/2020

# Expectations for Submitter
Submitter can transmit a VXU with this information and process the ACK returned.

# Expectations for Receiver
IIS can receive the patient request and does not reject the data because it contains priority group information.

# Example 

[Example A](../blob/master/test%20cases/tc2.2a.hl7.txt)

[Example B](../blob/master/test%20cases/tc2.2b.hl7.txt)