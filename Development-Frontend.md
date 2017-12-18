## Dependencies

[Docker]https://docs.docker.com/docker-for-mac/install/) | [Docker](https://docs.docker.com/compose/install/) (installed with Docker on OSX)

## Installing Development Environment

Install Dependencies

Clone repository with and cd into repo.
```
$ git clone git@github.com:effortless-technologies/elt-marketplace-wp.git
$ cd elt-marketplace-wp
```

Before upping DB and WP, developer must geting `wp-config.php` from a fellow developer.

Up the DB with the following command.
```
$ docker-compose.yaml
```

Import the database using what tool makes sense. It is suggested to use [Sequel Pro]
(https://sequelpro.com/) for OSX users. To connect to the db, find credentials in the wp-config.php retrieved from fellow developer. The DB will be persistent, so use this once.

Up WP with the following command. Port `3000` must be used.
```
$ php -S localhost:3000
```

Visit (localhost:3000) and Marketplace should be running.

## Upping Development Environment

Up the DB with the following command.
```
$ docker-compose.yaml
```

Up WP with the following command. Port `3000` must be used.
```
$ php -S localhost:3000
```

Visit (localhost:3000) and Marketplace should be running.
