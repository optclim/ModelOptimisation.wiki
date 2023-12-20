**This page is now irrelevant - kept in case of future need but the requirement explained below disappeared when NCAS and ARCHER systems folk cooperated in deploying puma2 in October 2023.**
 The role of GeosMeta with OptClim2 for UKESM
PUMATEST _**was**_ a server run by NCAS in part to manage and run Rose/Cylc suites.  These define workflow that builds and runs UKESM. With OptClim2, models generate data in turn used to generate parameters sets for new models.  In effect we wish to treat PUMATEST as a service for receiving requests for model clones and for initiating a Rose suite. Cloning entails simply copying a pre-existing Rose suite
 
It was hoped that a  script on PUMATEST and  invoked from ARCHER2 would control the cloning and suite management There were two simple possibilities that proved unusable: 
1.	Using ssh to run a script on PUMATEST– but its 2FA makes that impossible from a batch job. 
2.	Use “cylc broadcast” to send data from ARCHER2 , within a Cylc suite to PUMATEST.  That is unsupported for PUMATEST and ARCHER2. 
 
It is hoped that the intended new PUMA will be deployed in the same administrative domain as ARCHER2 – so the 2FA issue will disappear and an ssh command can then be run on new PUMA.   Unable to defer the work with UKESM to await the new PUMA, we established the communication from ARCHER2 to PUMATEST using a prototype service called GeosMeta, which we had developed here in Edinburgh.    
 
GeosMeta (https://www.wiki.ed.ac.uk/display/GeosMeta/GeosMeta) was developed to use a document-oriented database in MongoDB where each document is in effect a python dictionary.  Initially developed for use from any and all of the various computers a research team might use (university cluster, ARCHER2, JASMIN…), this was used to provide in effect a message passing layer for OptClim2. This permitted python code to write/read from the Mongo database.  Users are registered and authenticated.  Documents are associated with projects to which users are given rights. GeosMeta is a RESTful web-service, built on Flask (https://flask.palletsprojects.com/en/2.1.x/ ) and EVE [https://docs.python-eve.org/en/stable/].   

With GeosMeta we also use indexing of reserved keywords to speed database access (a user-defined class of documents for example), and have added server-side functionality for specific cases that are beyond OptClim2 requirements (allowing inputs, processing and outputs to be held as metadata and linked to give provenance of files in inferred workflow).    

We tested GeosMeta on ARCHER2 and PUMATEST, using its python client software. When used with OptClim, an overarching Cylc workflow on PUMATEST polled GeosMeta to receive requests from ARCHER2, defining the numbers of new clones, if any, that were needed. These requests were then satisfied on PUMATEST.   Each request made from ARCHER2 was a new document in GeosMeta with a status field that is updated when PUMATEST has satisfied the request.  This does mean that at present OptClim2 users with UKESM need also to register with us at University of Edinburgh as a user of GeosMeta – but we hope the necessity of using GeosMeta will be lifted with the anticipated new PUMA, although it might prove to be of added value for tracking provenance in some future cases.


