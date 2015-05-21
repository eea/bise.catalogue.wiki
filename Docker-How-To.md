This page describes how to set up a docker instance and starts from the premise that you already have `docker-composer` installed.

## Setup

    docker-compose build
    docker-compose run web rake db:create
    docker-compose run web rake db:migrate

## Running

    docker-compose up