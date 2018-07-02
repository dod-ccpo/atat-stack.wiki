To get started with the ATAT project, you will need to understand the following concepts.

# Application Architecture
The ATAT Stack is a microservices-oriented architecture.

## Frameworks
* [Flask](http://flask.pocoo.org/)
* [Tornado](http://www.tornadoweb.org/en/stable/)

## Repository Descriptions
* **atat-stack** - (this repo) helps runs frontend + services together for local development
* **atst** - frontend application
* **requests-queue** - service
* **authid** - service
* **authz** - service
* **fundz** - service
* **logz** - service
* **atat-ansible** - devops orchestration configuration
* **atat-app-builder** - helps with creating base docker images

***
# Getting Started
## Step 1
Clone or download the [atat-stack](https://github.com/dod-ccpo/atat-stack) repo in order to get local development set up. Once you've set up this repo, you're able to contribute to all layers of the atat application stack.

## Step 2 - Environment QuickStart Setup
* Install [Docker](https://docs.docker.com/install/)
* Install [Homebrew](https://brew.sh/) (as necessary to install other dependencies)
* Install [Node](https://nodejs.org/en/)
* Install [Postgresql 9.4+](https://www.postgresql.org/) (via homebrew)
* Install Python 3.6+
* Install pip (make sure your pip is working and up to date)

## Step 3 - Scripts
ATAT repositories follow the same script structure per the [scripts-to-rule-them-all](https://github.com/github/scripts-to-rule-them-all) convention.
* `script/setup` - runs the commands that are useful for initial application setup
* `script/server` - runs the commands that will serve up the application
* `script/update` - runs the commands that will install any new dependences after initial application setup
* `script/test` - runs the tests for the application

## Step 4 - Contributing
To contribute to a specific service/application, code should be committed to their corresponding repository. Not the *atat-stack* repo. Each repo has additional getting started commands which can be seen in their corresponding README.


***
### Debugging Setup
When setting up the atat-stack repo, a `services` directory is auto-created with log files to help troubleshoot issues when it tries to activate services which are defined in `services.ini`.
* Possible Issue #1 - permissions. Make sure permissions for the folders are correct for npm, node_modules, python, etc.
* Possible Issue #2 - forgetting to create a superuser for postgres
* Possible Issue #3 - making sure the ports are available. *atat-stack* currently uses port 8000-8004 as defined in each repos' `base.ini` configuration

```
Ports
- atst                  8000
- authnid               8001
- authz                 8002
- requests-queue        8003
- fundz                 8004
```