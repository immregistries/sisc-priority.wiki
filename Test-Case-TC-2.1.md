# Test Case
Patient priority status is evaluated – Population group and tier determined

# Description
Andrea Glover is a Health care provider in long-term care facility. As an employee of this facility, Andrea is signed up to receive the covid-19 vaccination when it becomes available. 

# Data
* patient: Andrea Glover
* patient phone: 323-455-8832
* Pandemic: Pandemic 2020 - COVID
* Population Group: Health care providers in long-term care facilities
* Tier: Tier 1
* Determination Date: 06/05/2020

# Expectations for Submitter
Submitter can transmit a VXU with this information and process the ACK returned.

# Expectations for Receiver
IIS can receive the patient request and does not reject the data because it contains population group and tier information.

# Example HL7 Messages

[Example A](../blob/master/test%20cases/tc2.1a.hl7.txt)

[Example B](../blob/master/test%20cases/tc2.1b.hl7.txt)