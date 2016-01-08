Create a directory that will hold the components, and switch there:

    mkdir /srv/cedar
    cd /srv/cedar

Download the components:

    git archive --format=tar \
    --remote=https://github.com/metadatacenter/cedar-template-editor.git refactor/backend \
    | tar -xf -