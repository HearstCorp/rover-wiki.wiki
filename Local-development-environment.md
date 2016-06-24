## Prerequisites
- Homebrew (http://brew.sh)
- VirtualBox v5.0.16 (4.x will not work) (https://www.virtualbox.org/wiki/Downloads)
- A quay.io account and access to the Hearst org (ask a DevOps engineer for access)

## Quick Start

1. Install the docker tools (or run brew update/brew upgrade if already installed)

        brew install docker docker-machine docker-compose


2. Install Dinghy (or run brew update/brew upgrade/dinghy upgrade if already installed)
        
        brew tap codekitchen/dinghy
        brew install dinghy
        dinghy create --provider virtualbox

4. Export docker env vars

        $(dinghy shellinit)

5. Login to quay.io

    1. Generate an encrypted password by logging in at https://quay.io, clicking your username in the top right corner, selecting account settings and finally clicking the "Generate Encrypted Password" button.

    2. Login with docker - supply the encrypted password you generated in the previous step when prompted
    
            docker login quay.io

6. Get latest docker images:

        docker-compose pull --ignore-pull-failures

7. Start the docker services

        docker-compose up -d

You should now be able to access rover at [http://rover.docker/](http://rover.docker/)

### Customizing your containers

You can add a [local `docker-compose.override.yml` file](https://docs.docker.com/compose/extends/) at the root of your repo to export ports or rename containers as needed. 

### Running unit tests

    # running the entire suite
    docker-compose run --rm rover-test python manage.py test
    # running specific module
    docker-compose run --rm rover-test python manage.py test content.tests.test_api
    # running specific tests
    docker-compose run --rm rover-test python manage.py test content.tests.test_api:ContentTests.test_create_adcategory

### Settings

When using Docker for local development, settings will use the _docker.py_ settings, and NOT _dev.py_

### Authentication

To enable full authentication for local development, set the ENV variable (case matters):

    ROVER_AUTHENTICATION=True

### Useful commands
* Shell access

        docker exec -it rover-only sh

* SMTP server for testing

    Log in to shell as shown in command above and run the following to get smtp output in stdout
 
        python -m smtpd -n -c DebuggingServer localhost:25

* Delete all docker containers that are not running

        docker rm -v $(docker ps -a -q -f "status=exited")

* Delete all orphaned docker images

        docker rmi $(docker images -a -q -f "dangling=true")

* Delete all orphaned docker volumes

        docker volume rm $(docker volume ls -q -f "dangling=true")

* Nuke the entire docker universe (will have to restart dinghy, rebuild/re-pull and re-run all containers and reload all data)

        docker rm -f -v $(docker ps -a -q) && docker rmi -f $(docker images -q) && docker volume rm $(docker volume ls -q)

### Troubleshooting
Some basic commands for troubleshooting

* Are all dinghy services running?

        dinghy status

* Are all containers running?

        docker ps

* Is there any information in the logs?

        docker-compose logs

* Do you have the latest versions of the images? (Be aware that this might overwrite your postgres container)

        docker-compose pull

* Has a new pip dependency been added, and `docker-compose up` fails?

        docker-compose pull
        docker-compose up

* Are you unable to run tests via `docker-compose run --rm rover-test python manage.py test`? 

        docker-compose build --no-cache rover-test

### Fun with the REPL

Quick REPL access is available via: `docker exec -it rover-only-test python manage.py shell`. However, the `ipython` history isn't saved by default. You can work around this by telling `rover-test` to be a long-lived container, and by mapping its `ipython` dir to your host machine. 

Add the following to your `docker-compose.override.yml`:
````
  rover-test:
    volumes:
      - /Users/your_user_name/.docker.ipython:/root/.ipython
    command: tail -f /dev/null
````

Your `ipython` history should now persist even after you kill the `rover-test` containers and rebuild them.


### Initial brand data

These can be imported using:

```
./manage.py loaddata brands
```

### Importing data from another Rover instance

Rather than loading the brands fixtures, you can replace your DB with a copy of the Rover dev DB:

    # export ROVER_DB_HOST=<Rover dev DB host> PGPASSWORD=<Rover dev DB password>
    $ pg_dump -h $ROVER_DB_HOST -O -U mediaos mediaos | gzip > dev_dump.sql.gz
    $ docker exec -it rover-postgres bash
    # export PGPASSWORD=password
    # dropdb -U postgres postgres
    # createdb -U postgres postgres
    # zcat dev_dump.sql.gz | psql postgres postgres

You'll get some errors because the DB user in Docker isn't called `mediaos`; ignore them.

### Resetting the database

There may be times where you want to reset the database to a clean slate (i.e. remove all data). A django command is available for this: https://docs.djangoproject.com/en/1.9/ref/django-admin/#flush

    ./manage.py flush