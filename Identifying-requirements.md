The following step, after the definition of the domain, is to identify a scenario that well suits the requirements, which are to create different independent and reusable services, that cover all the different parts of a SOA architecture and to orchestrate them to achieve a goal. 

The scenarios this project tackles are:
1. A patient, by using an external application, wants to push health data - i.e. measurement of weight, blood pressure, etc... - to her/his General Practitioner
2. A physician prescribes a drug to a patient. This information shall be enriched with other data, such as for example [information about the manufacter and the warning labels](https://open.fda.gov/apis/drug/) and pushed to the patient's GP which is unknown to the prescriptor.
3. The Local Health Trust has to conduct a survey on the population to target potential vulnerable individual to a given disease, by retrieving data from the GPs' EHR.