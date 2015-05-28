This page describes how to set up a docker instance and starts from the premise that you already have `docker-composer` installed.

## Building a new image

Since there are a lot of gem dependencies that point to GitHub repositories master branches, the Gemfile.lock will modify almost all the time a new build is built.

An workaround would be to:

    rm Gemfile.lock
    docker build -t eeacms/bise.catalogue .
    docker run eeacms/bise.catalogue cat Gemfile.lock > Gemfile.lock
    git commit ... # updated Gemfile.lock

## Setup

    docker-compose build
    docker-compose run web rake db:create
    docker-compose run web rake db:migrate

## Running

    docker-compose up