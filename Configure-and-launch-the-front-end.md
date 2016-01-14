Change to UI project:
    
    cd /srv/cedar/cedar-template-editor/

###Configure
Edit the REST API Endpoint URL:

    vi app/scripts/services/url-service.js

Change the _apiService_ value:

    var apiService = 'http://data.metadatacenter.net';

###Launch
Install all the project dependencies (you only need to do this once):

    npm install

Generating Ontology and Value Set caches (you only need to do this when something changes in the source of the cache)

    gulp cache-ontologies
    gulp cache-value-sets

Start the server
    
    gulp

###Verify
Verify the application from the browser

http://cedar.metadatacenter.net/