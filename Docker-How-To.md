# Intro

This page describes how to set up a docker instance and starts from the premise that you already have `docker-composer` installed.

    docker-compose build
    docker-compose run web rake db:create
    docker-compose run web rake db:migrate
    docker-compose up