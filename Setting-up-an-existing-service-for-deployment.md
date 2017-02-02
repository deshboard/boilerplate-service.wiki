## Prerequisites

- up to date [Docker](https://www.docker.com/) (known to work with 1.13.0)
- up to date [Docker Compose](https://docs.docker.com/compose/) (known to work with 1.10.0)
- [Glide](http://glide.sh/) (known to work with 0.12.3)
- make


## Setup

Before starting any Docker containers you might want to setup your own port forwarding rules based on `docker-compose.override.yml.example`. These are sane recommendations which you are free to modify (eg. necessary when you work on multiple projects at the same time).

``` bash
$ cp docker-compose.override.yml.example docker-compose.override.yml
```

Run the following commands to prepare and start the Docker environment:

``` bash
$ make setup
$ make start
```


## Development

To develop and build the service locally, you need to install Go dependencies:

``` bash
$ make install
```