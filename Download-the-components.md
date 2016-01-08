Create a directory that will hold the components, and switch there:

    mkdir /srv/cedar
    cd /srv/cedar

The following repos are needed to run the application:

* https://github.com/metadatacenter/cedar-template-editor.git
* https://github.com/metadatacenter/cedar-template-server.git

There are several ways to download it:

* download from GitHub as an archive
* save from GitHub using their desktop application
* clone it from GitHub
* export it from GitHub using the subversion support

We are presenting the Subversion way to do it:

Install subversion:
    yum install svn

Export the repos:
    sudo svn export https://github.com/metadatacenter/cedar-template-editor/trunk cedar-template-editor
    sudo svn export https://github.com/metadatacenter/cedar-template-server/trunk cedar-template-server

Download the components:

    git archive --format=tar \
    --remote=https://github.com/metadatacenter/cedar-template-editor.git refactor/backend \
    | tar -xf -