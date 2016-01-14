Change to the back end directory

    cd /srv/cedar/cedar-template-server/

Build the code

    mvn clean install -DskipTests=false

Change to template server directory

    cd /srv/cedar/cedar-template-server/cedar-template-server-play/

Launch the temnplate server

    mvn play2:run

Change to repo server directory

    cd /srv/cedar/cedar-template-server/cedar-repo-server-play/

Launch the template server

    mvn play2:run