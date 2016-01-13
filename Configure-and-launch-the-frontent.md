Change to UI project:
    
    cd /srv/cedar/cedar-template-editor/

Edit the REST API Endpoint URL:

    vi app/scripts/services/url-service.js

Change the _apiService_ value:

    var apiService = 'http://data.metadatacenter.net'; 

Install all the project dependencies:

    npm install

Start the server
    
    gulp

Verify the application from the browser

http://cedar.metadatacenter.net/