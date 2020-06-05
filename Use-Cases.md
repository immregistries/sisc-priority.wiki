# This section will describe some of the use cases that the group sees as potentially being needed in regards to Priority Group Messaging.

* Case Name - Example
*  * Actors - Who is establishing the process or using the process.
*  * Description - Description of the process.
*  * Expected Outcome - Describes the expected output of the process.
*  * General messaging guidance - Describes how to submit mass vaccination event, population groups, tier and effective date in a HL7 message.

EHR/EMR/Outside system specific needs:

* Patient(Client) Level Mass Vaccination Identification
* * Actors - Provider & Patient & Submitting System & Receiving System
* * Description - Provider identifies what population group and/or tier the patient is in for the mass vaccination event and records that information in the submitting system. 
* * Expected Outcome - Providers system sends the mass vaccination event information as well as the population group and/or tier the patient is in over to the IIS.
* * General messaging guidance - Describes how to submit mass vaccination event, population groups, tier and effective date in a HL7 message.
* * * No Vaccine Administered RXA Segment
* * * OBX group submission
* * * * Mass vaccination event information
* * * * Population group information
* * * * Tier information

RXA|0|1|20200605||998^No Vaccine Administered^CVX|999||||||||||||||NA|A

OBX|1|CE|TPG_PAND^Priority Group - Pandemic^99TPG|1|P2020-Flu^Pandemic 2020 - Influenza^99TPG||||||F|||20200524

OBX|2|CE|TPG_POP_GRP^Priority Group - Population Group^99TPG|1|PG01^Deployed \T\ mission essential personnel^99TPG||||||F|||20200654

OBX|3|CE|TPG_TIER^Priority Group - Tier^99TPG|1|T1^Tier 1^99TPG||||||F|||20200524

* Patient Mass Vaccination Vaccine Administration
* * Actors - Provider & Patient & Submitting System & Receiving System
* * Description - Provider identifies what population group and/or tier the patient is in for the mass vaccination event and records that information in the submitting system.  Patient is identified as being in the population group and/or tier that is being vaccinated currently.  Patient receives the vaccine available for the mass vaccination event. 
* * Expected Outcome - Providers system sends the mass vaccination event information as well as the population group and/or tier the patient is in over to the IIS as well as the vaccine information that was administered to the patient.
* * General messaging guidance - Describes how to submit mass vaccination event, population groups, tier and effective date in a HL7 message.
* * * OBX group submission
* * * * Mass vaccination event information
* * * * Population group information
* * * * Tier information

OBX|1|CE|TPG_PAND^Priority Group - Pandemic^99TPG|1|P2020-Flu^Pandemic 2020 - Influenza^99TPG||||||F|||20200524

OBX|2|CE|TPG_POP_GRP^Priority Group - Population Group^99TPG|1|PG01^Deployed \T\ mission essential personnel^99TPG||||||F|||20200654

OBX|3|CE|TPG_TIER^Priority Group - Tier^99TPG|1|T1^Tier 1^99TPG||||||F|||20200524

* System outside of IIS wants to view mass vaccination event and/or population group and/or tier.
* * Actors - Provider & IIS 
* * Description - Provider has a patient show up and wants to query the IIS via Z34 or Z44 to identify whether the patient is in the category and/or priority group and/or tier being recommended for vaccination for the mass vaccination event currently.
* * Expected Outcome - Providers system sends a query message either a Z34 or Z44 and the IIS returns mass vaccination event and/or category and/or tier of the patient if it is known.

* Identify individuals who need a secondary dose based on mass vaccination event and/or population group and/or tier.
* * Actors - Provider & IIS 
* * Description - There is the need to administer a second dose of the vaccine after a certain period of time and the provider would like to query the IIS in order to identify all individuals within a mass vaccination event and/or category and/or tier that need that secondary dose for reminder recall purposes.
* * Expected Outcome - Providers system sends a query message to IIS with a mass vaccination event and/or category and/or tier and the IIS returns a list of patients that need the second dose.

IIS Specific Needs:

* Be able to identify specific distribution sites with specific patients identified within mass vaccination event and/or population group and/or tier.
* * Actors - IIS & Provider Site & Patients
* * Description - There is a need to be able to identify distribution sites that contain perhaps specific patients that pertain to a specific mass vaccination event and/or population group and/or tier.
* * Expected Outcome - IIS should be able to identify the best points of distribution sites based on mass vaccination event and/or population group and/or tier information for patients within the IIS and relationships that patient has or has had with specific providers in the past.

* Be able to identify vaccines(vaccine level) administered by mass vaccination event and/or population groups and/or tier via reporting
* * Actors - IIS & Provider Site
* * Description - There is a need to be able to identify the vaccines that have been administered by mass vaccination event and/or population group and/or tier and report accordingly in a timely fashion within 7 days of administration.
* * Expected Outcome - IIS should be able to run reporting to identify vaccines administered by mass vaccination event and/or population group and/or tier in a timely fashion.

* Be able to identify vaccines(patient level) administered by mass vaccination event and/or population group and/or tier via reporting
* * Actors - IIS & Provider Site
* * Description - There is a need to be able to identify the patient that have been administered by mass vaccination event and/or population group and/or tier and report accordingly in a timely fashion within 7 days of administration.
* * Expected Outcome - IIS should be able to run reporting to identify patients administered vaccines by mass vaccination event and/or population group and/or tier in a timely fashion.

* Be able to run reminder/recall reports for additional vaccine(series) based on mass vaccination event and/or population group and/or tier.
* * Actors - IIS & Provider Site
* * Description - There is a need to be able to identify the patients who have been administered specific vaccines and fall within a specific mass vaccination event and/or population group and/or tier so that in case of a reminder/recall needs to be generated for those patients who may need to receive an additional dose or a different vaccine that is more effective.
* * Expected Outcome - IIS should be able to run reporting to identify patients administered vaccines by mass vaccination event and/or population group and/or tier for reminder and recall of individuals administered a specific vaccine.

