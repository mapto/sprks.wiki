Some parameters in the estimation of risk and cost depend on the company, and need to be derived from the scenario.

For a latest version of the company model [look at the code](https://github.com/mapto/sprks/blob/master/models/company.py). We will use this as a source for the following data:
* Company size (units in code represent 1,000 employees)
* Distribution of workforce, locations where they log in (relevant for risk) and devices they use (also risk-relevant).
* Support Staff (units in code represent support staff per 1000 employees). So total number of support staff will be company.support * company.size
The current number of systems is the combination of all employees x locations x devices, but these should be introduced gradually to the user so that they are used only when needed.
For further information (if it is not in company.py, then it is not directly used, but is rather part of the game world) there is a document (Dropobox->Specification->Global Sparks Profile.docx), describing the company and many details about it. 