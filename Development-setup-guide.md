You should use Docker for local development. 

In order to setup Docker locally, please refer to the instructions at: https://docs.docker.com/installation/

The orchestration is available at: https://github.com/eea/eea.docker.bise.catalogue . The development setup will automatically mount the source code into the web container, so any changes you are doing locally will be reflected instantly in the container. 

Steps for setting up:

    # clone orchestration
    git clone https://github.com/eea/eea.docker.bise.catalogue.git
    cd eea.docker.bise.catalogue
    # clone sourcecode
    mkdir -p src
    cd src
    git clone https://github.com/eea/bise.catalogue.git
    # modify config
    ## edit files in config/
    # start the instance
    cd ..
    docker-compose up

You will see the logs from all the containers in the standard output. To stop it, hit Ctrl+C. If any container is left alive, run:

     docker-compose stop