# CIVET
Continuous Integration, Verification, Enhancement, and Testing

[Moosebuild](https://www.moosebuild.org) written in Django.

### Adding recipes

Civet now relies on a separate Git repository to store all recipe information.
Recipes are in python ConfigParser format.
See [INL civet_example_recipes](https://github.com/idaholab/civet_example_recipes) for examples.
The general procedure is the following:

1. Fork github.com:idaholab/civet_recipes
2. Clone your fork:

    `git clone git@github.com:<username>/civet_recipes`

3. Create a feature branch off of devel

    `git checkout devel`

    `git checkout -b feature_branch`

4. Make changes and commit and push back up to Github.

    `git commit -a -m"Git commit message"`

    `git push origin feature_branch`

5. Submit a pull request against idaholab/civet_recipes `devel` branch. This will
initiate testing and make sure your changes are valid. Someone will need to review
and merge your pull request before it will be active.

Two of the most important parts of the recipe file are:
* `build_user`: The user that this recipe will be attached to.
Jobs created from this recipe can only be run with clients that know the build key assigned to this user.
For example, if you put your username here then the INL clients will **NOT** run these recipes and you will
have to run your own client.
* `repository`: The repository that the Civet server will receive events for. This can be any repository on any
supported Git server (GitHub, GitLab, BitBucket) that we can receive events for.

### Running your own client

The client requires the `requests` and `DaemonLite` python modules to run. Install them via `pip` or
whatever installation method you prefer.


There are two main pieces of information you need to run your own client.

1. Server URL: For example https://www.moosebuild.org
2. Build key: This is generated for you when you first sign in to Civet and will
be displayed on the "recipes" page. This should not be shared.

#### Basic client

The basic client is `client/client.py`. It is intended to run via command line or cron. All
parameters are put on the command line. You will also need to set and export the `BUILD_ROOT`
environment variable to where you want all testing done.
Other useful environment variables include:
* `MOOSE_JOBS` : Will cause `make` and `run_tests` to use `-j $MOOSE_JOBS`
* `MAKE_JOBS` : Will cause `make` to use `-j $MAKE_JOBS`. Overrides `MOOSE_JOBS`
* `MAX_MAKE_LOAD` : Will cause `make` to use `-j $MAKE_JOBS -l $MAX_MAKE_LOAD`
* `TEST_JOBS` : Will cause `run_tests` to use `-j $TEST_JOBS`. Overrides `MOOSE_JOBS`
* `MAX_TEST_LOAD` : Will cause `run_tests` to use `-j $TEST_JOBS -l $MAX_TEST_LOAD`

An example command line might be (executed in the `client` directory):

`./client.py --url https://www.moosebuild.org --build-key <Your assigned key> --configs linux-gnu --name <username>_client --insecure`

#### INL client

The INL client is in `client/inl_client.py` and is what is used internally at INL. It runs as a daemon and has the ability
to load different modules based on the build config. It can also poll more than one Civet
server. At the top of `client/inl_client.py` is where you configure the servers ( and the associated build keys ) as well
as what modules are loaded on a particular build config.

`BUILD_ROOT` and `MOOSE_JOBS` environment variables are set automatically but you can still export
`MAKE_JOBS`, `MAX_MAKE_LOAD`, `TEST_JOBS`, and `MAX_TEST_LOAD`.

To start the client, an example command might be:
`./inl_client.py --num-jobs 12 --client 0 --daemon start`

To quit the client, an example command might be:
`./inl_client.py --num-jobs 12 --client 0 --daemon stop`

### Setting up private client with moosebuild.org

In this scenario you want to run your own client to test a repository but you
want the results to be hosted on [moosebuild](https://www.moosebuild.org).
You will first need to create recipes that will be activated for your
repository that you are interested in testing. See the "Adding recipes" section above.
In each of the recipes you will need to set `build_user` to your username and `repository`
to the full git path of the repository. For example `git@github.com:username/new_repo`.

##### Webhook

We try to automatically install the correct webhook on your repository to notify moosebuild when an event occurs.
If we don't have access to do that on your repository then you will need to install a webhook
manually on your repository. Go to your repository on GitHub and then to `Settings->Webhooks & services->Add webhook`.

* Payload URL: https://www.moosebuild.org/github/webhook/YOUR_BUILD_KEY/
* Content type: application/json
* Secret: blank
* Keep SSL verification disabled.
* Events: Pull request, Push

Once that is enabled moosebuild.org will receive pull request and push events and setup the appropriate jobs to be run
by your client.
Then you should be able to run your own client, see "Running your own client" above.

### Server Installation

These are the instructions to get a basic Django web server for CIVET up and running.

#### Getting the repo

To get the CIVET source code:

    git clone https://github.com/idaholab/civet.git

This creates a directory in `$PWD/civet`.
Further instructions will be based out of this directory.

#### Environment

It is recommended to setup a python virtual environment for CIVET to ensure that exact versions of python
dependencies are installed. This can be either a `conda` environment, a `virtualenv`, or whatever you prefer.
Once inside the environment, and in the `civet` directory run:

    pip install -r requirements_test.txt

This installs the bare minimum dependencies for CIVET to work.

#### Basic database setup

By default Django uses MySQL for its database. This should really only be used for development or for a
server with **very** light load. To use another database please consult the Django documentation on how
to configure `civet/settings.py` to use it.
Regardless of the database, these steps need to be performed:

    ./manage.py makemigrations
    ./manage.py migrate
    ./manage.py createsupseruser

The `createsuperuser` step creates a user with admin privileges. The password should be strong and kept secret.
If any of these steps fails then make sure you have a suitable python environment.

For a standard server that can interact with github.com, gitlab.com, and bitbucket.org:

    ./manage.py loaddata public.json

If you are using an internal version of GitHub or GitLab then additional steps would be required and will
not be covered here.

At this point you should be able to run:

    ./manage.py runserver

which starts a local webserver at http://localhost:8000 .
Going to this URL in a browser should show a basic CIVET homepage. It will be basically empty since there is no data in the database.

#### Settings

See `civet/settings.py` for various settings.
The defaults are setup for testing.
For production there are several settings that should be changed.

* `SECRET_KEY` need to be set to a randomly generated string. Be careful to not commit this to your repo if it is publicly accesible.
* `DEBUG` should be set to `False`
* `REMOTE_UPDATE` should be set to `True`
* `INSTALL_WEBHOOK` should be set to `True`
* `WEBHOOK_BASE_URL` should be set to URL for a git server will be able to contact.
* `ABSOLUTE_BASE_URL` should be set to the absolute URL for the server

Additionally, set the client_id/secret generated by the git server. For example, set `GITHUB_CLIENT_ID` and `GITHUB_SECRET_ID`
to the values generated by GitHub under `<user icon> -> Settings -> OAuth applications`.