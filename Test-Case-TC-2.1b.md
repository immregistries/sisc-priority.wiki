# Test Case

Patient priority status is evaluated – Population group and tier determined

# Description

Rebecca Chan is a healthy employee in the banking sector during a low severity flu pandemic. Her priority group status is evaluated during a routine visit to her PCP. She is determined to be in a "not targeted" priority group and is not administered an immunization. This is reported to the immunization registry.

# Data
* patient: Rebecca Chan
* patient phone: 323-455-6732
* Pandemic: Pandemic 2020 - Influenza
* Population Group: Banking & finance, chemical, food & agriculture, pharmaceutical, postal & shipping, & transportation sector personnel (critical infrastructure with greater redundancy)
* Tier: Not Targeted
* Determination Date: 05/05/2020

# Expectations for Submitter

Submitter can transmit a VXU with this information and process the ACK returned.

# Expectations for Receiver

IIS can receive the patient request and does not reject the data because it contains population group and tier information.

# Example HL7 Messages
[Example #1](https://github.com/immregistries/sisc-priority/blob/master/test%20cases/test%20case%20tc%202.1b.txt)