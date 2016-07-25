# Install Instructions

The following instructions will allow you to set up the patient matching test harness on Ubuntu 16.04.1.

## Prerequisites

This project depends on the backend services provided by the [ptmatch](https://github.com/mitre/ptmatch) library. You can see the architecture below:

![Patient Matching Setup Diagram](https://raw.githubusercontent.com/wiki/mitre/ptmatch-frontend/PatientMatchingSetup.png)

To install the full suite of tools:
* Follow the instructions for [installing node-cqm-engine](https://github.com/mitre/node-cqm-engine/wiki/Ubuntu-16.04.1-Installation). This will provide the backend to calculate electronic Clinical Quality measures. This calculation engine runs on [node.js](https://nodejs.org/en/). By leveraging a JavaScript environment, we can leverage the same quality measure code used by [Bonnie](https://bonnie.healthit.gov/) and [Cypress](http://projectcypress.org/).
* Next, follow the instructions to [install ecqm](https://github.com/mitre/ecqm/wiki/Ubuntu-16.04.1-Installation). This will set up a [Go](https://golang.org/) based application hosting a number of services. It will provide services to kick off and retrieve eCQM calculations. It will provide the services for the patient matching test harness, by leveraging the [ptmatch](https://github.com/mitre/ptmatch) library. Finally, it incorporates a [FHIR](https://www.hl7.org/fhir/) server.

Once you have these prerequisites installed, you can prepare the front end web application.

## Install node.js

If you followed the instructions for ecqm, particularly the [section on setting up the front end](https://github.com/mitre/ecqm/wiki/Ubuntu-16.04.1-Installation#install-the-ecqm-front-end), you should have node.js and npm set up already. If you didn't set up the ecqm front end, please make sure that you alias nodejs so that dependent libraries can find it:

    sudo ln -s /usr/bin/nodejs /usr/bin/node

Once node.js and npm are properly installed and configured, you can clone and build the source code:

    git clone https://github.com/mitre/ptmatch-frontend.git
    cd ptmatch-frontend
    npm install
    npm start

## Serving and accessing the frontend

The following commands will start the go based server:

    cd $HOME/go/src/github.com/mitre/ecqm
    go run server.go -assets $HOME/ptmatch-frontend/dist/

You should now be able to access the user interface by visiting http://localhost:3001.