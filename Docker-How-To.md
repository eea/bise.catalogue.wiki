## Building a new image

Since there are a lot of gem dependencies that point to GitHub repositories master branches, the Gemfile.lock will modify almost all the time a new build is built.

An workaround would be to:

    rm Gemfile.lock
    docker build -t eeacms/bise.catalogue .
    docker run eeacms/bise.catalogue cat Gemfile.lock > Gemfile.lock
    git commit ... # updated Gemfile.lock

