When developing the UI components, which are entirely Wordpress right now, we must set up a local environment to make changes in parallel with API changes. To setup Wordpress locally, follow the instructions [here](https://skillcrush.com/2015/04/14/install-wordpress-mac/).

After following the tutorial, one must change the DB settings in the `wp-admin.php` to the development settings. The development settings can be found [here](http://localhost:8888/MAMP/?language=English). (Pending that you kept the default ports when setting up the local environment)

Next, create a user name and password. These credentials will be used for your local environment from now on. After making credentials, Wordpress will setup the DB.