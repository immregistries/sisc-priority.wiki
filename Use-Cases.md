# This section will describe some of the use cases that the group sees as potentially being needed in regards to Priority Group Messaging.

* Case Name - Example
*  * Actors - Who is establishing the process or using the process.
*  * Description - Description of the process.
*  * Expected Outcome - Describes the expected output of the process.

EHR/EMR/Outside system specific needs:

* Patient Pandemic Identification
* * Actors - Provider & Patient
* * Description - Provider identifies what category/priority group/tier the patient is in for the pandemic event and records the pandemic event/category/priority group/tier information.
* * Expected Outcome - Providers system sends the Pandemic Event information as well as the category/priority group/tier the patient is in over to the IIS.

* Patient Pandemic Vaccine Administration
* * Actors - Provider & Patient
* * Description - Provider identifies what category/priority group/tier the patient is in for the pandemic event and records that information.  Patient is identified as being in the tier that is being vaccinated currently.  Patient receives the vaccine available for the pandemic event.
* * Expected Outcome - Providers system sends the Pandemic Event information as well as the category/priority group/tier the patient is in over to the IIS as well as the vaccine information that was administered to the patient.

* System outside of IIS wants to view pandemic event/category/priority group/tier a patient is in.
* * Actors - Provider & IIS
* * Description - Provider has a patient show up and wants to query the IIS via Z34 or Z44 to identify whether the patient is in the category/priority group/tier being recommended for vaccination for the pandemic event currently.
* * Expected Outcome - Providers system sends a query message either a Z34 or Z44 and the IIS returns pandemic event/category/priority group/tier of the patient if it is known.

* Identify individuals who need a secondary dose based on pandemic event/category/priority group/tier.
* * Actors - Provider
* * Description - There is the need to administer a second dose of the vaccine after a certain period of time and the provider would like to query the IIS in order to identify all individuals within a pandemic event/category/priority group/tier that need that secondary dose for reminder recall purposes.
* * Expected Outcome - Providers system sends a query message to IIS with a pandemic event/category/priority group/tier and the IIS returns a list of patients that need the second dose.

IIS Specific Needs:

* Be able to identify specific distribution sites with specific patients identified within pandemic event/category/priority group/tier.
* * Actors - IIS & Provider Site & Patients
* * Description - There is a need to be able to identify distribution sites that contain perhaps specific patients that pertain to a specific pandemic event/category/priority group/tier.
* * Expected Outcome - IIS should be able to identify the best points of distribution sites based on pandemic event/category/priority group/tier information for patients within the IIS and relationships that patient has or has had with specific providers in the past.

* Be able to identify vaccines(vaccine level) administered by pandemic event/category/priority group/tier via reporting
* * Actors - IIS & Provider Site
* * Description - There is a need to be able to identify the vaccines that have been administered by pandemic event/category/priority group/tier and report accordingly in a timely fashion within 7 days of administration.
* * Expected Outcome - IIS should be able to run reporting to identify vaccines administered by pandemic event/category/priority group/tier in a timely fashion.

* Be able to identify vaccines(patient level) administered by pandemic event/category/priority group/tier via reporting
* * Actors - IIS & Provider Site
* * Description - There is a need to be able to identify the patient that have been administered by pandemic event/category/priority group/tier and report accordingly in a timely fashion within 7 days of administration.
* * Expected Outcome - IIS should be able to run reporting to identify patients administered vaccines by pandemic event/category/priority group/tier in a timely fashion.

* Be able to run reminder/recall reports for additional vaccine(series) based on pandemic event/category/priority group/tier.
* * Actors - IIS & Provider Site
* * Description - There is a need to be able to identify the patients who have been administered specific vaccines and fall within a specific pandemic event/category/priority group/tier so that in case of a reminder/recall needs to be generated for those patients who may need to receive an additional dose or a different vaccine that is more effective.
* * Expected Outcome - IIS should be able to run reporting to identify patients administered vaccines by pandemic event/category/priority group/tier for reminder and recall of individuals administered a specific vaccine.

