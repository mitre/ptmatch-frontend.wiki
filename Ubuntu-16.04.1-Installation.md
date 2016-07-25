# Install Instructions

The following instructions will allow you to set up the patient matching test harness on Ubuntu 16.04.1.

## Prerequisites

This project depends on the backend services provided by the [ptmatch](https://github.com/mitre/ptmatch) library. You can see the architecture below:

![Patient Matching Setup Diagram](https://raw.githubusercontent.com/wiki/mitre/ptmatch-frontend/PatientMatchingSetup.png)

To install the full suite of tools:
* Follow the instructions for [installing node-cqm-engine](https://github.com/mitre/node-cqm-engine/wiki/Ubuntu-16.04.1-Installation). This will provide the backend to calculate electronic Clinical Quality measures. This calculation engine runs on [node.js](https://nodejs.org/en/). By leveraging a JavaScript environment, we can leverage the same quality measure code used by [Bonnie](https://bonnie.healthit.gov/) and [Cypress](http://projectcypress.org/).
* Next, follow the instructions to [install ecqm](https://github.com/mitre/ecqm/wiki/Ubuntu-16.04.1-Installation). This will set up a [Go](https://golang.org/) based application hosting a number of services. It will provide services to kick off and retrieve eCQM calculations. It will provide the services for the patient matching test harness, by leveraging the [ptmatch](https://github.com/mitre/ptmatch) library. Finally, it incorporates a [FHIR](https://www.hl7.org/fhir/) server.