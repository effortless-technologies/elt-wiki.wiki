*These instructions have only been tested on OS X. Some links in the DB needed to be changed to localhost*

## Dependencies

[Docker](https://docs.docker.com/docker-for-mac/install/) | [Docker Compose](https://docs.docker.com/compose/install/) (installed with Docker on OSX)

## Installing Development Environment

1. Install Dependencies

2. Clone repository with and cd into repo.
```
$ git clone git@github.com:effortless-technologies/elt-marketplace-wp.git
$ cd elt-marketplace-wp
```

3. Retrieve development `wp-config.php` from a fellow developer.

4. Up the DB with the following command.
```
$ docker-compose up --build
```

5. Import the database using what tool makes sense. It is suggested to use [Sequel Pro](https://sequelpro.com/) for OSX users. To connect to the db, find credentials in the wp-config.php retrieved from fellow developer. The DB will be persistent, so use this once.

6. Open a new terminal window and `cd` into the WP source folder. Up WP with the following command. Port `3000` must be used.
```
$ php -S localhost:3000
```

7. Visit http://localhost:3000 and Marketplace should be running.

## Upping Development Environment

1. Up the DB with the following command.
```
$ docker-compose up --build
```

2. Open a new terminal window and `cd` into the WP source folder. Up WP with the following command. Port `3000` must be used.
```
$ php -S localhost:3000
```

3. Visit http://localhost:3000 and Marketplace should be running.

## Pulling Down Remote Branches for Q/A
You can find the 'terminal helper' docs here for navigating the OS file structure [here](https://github.com/effortless-technologies/elt-wiki/wiki/Terminal-Helpers)

See what branch your local environment is on.
```
$ git branch
```

Fetch remote branches and add them to your local environment.
```
$ git fetch
```

Change to working branch to one that was fetched.
```
$ git checkout <branch_name>
```

If newly made changes were created pushed to remote, to pull them down from remote origin to local environment.
```
$ git pull
```

To ensure that remote changes were pulled from the remote repo to the local environment, use:
```
$ git log
```

Another way to ensure that the local branch is the same as the remote branch is:
```
$ git diff <local branch> origin/<remote branch>
```
For example:
```
$ git diff master origin/master
```

Then compare the commit history returned in the terminal with those on the remote branch [here](https://github.com/effortless-technologies/elt-marketplace-wp/commits/master). Ensure that the branch being views on github is the same as remote. `git branch`

Find more information on git [here](http://rogerdudler.github.io/git-guide/).

## Test User
TODO: add creds and details on how to use the test user
