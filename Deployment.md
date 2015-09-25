Deployment can be quite easy if you follow these steps.


### Some dependencies ###

Before we start running some scripts you will need to have installed some dependencies.

#### A2 module ####

Why do you need [A2](https://github.com/e-ucm/a2) module?

Because it serves as a controlling point for the authentication and authorization between this module (rage-analytics-frontend) and the rage-analytics-backend module.

Start by checking out the [A2 delpoyment guide](https://github.com/e-ucm/a2/wiki/Deployment) and follow the instructions described there.

You might also want to check out the [A2 contributing guide](https://github.com/e-ucm/a2/wiki/Contributing) if you're going to change the source code.

#### A2 module ####

Why do you need [A2](https://github.com/e-ucm/a2) module?

Because it serves as a controlling point for the authentication and authorization between this module (rage-analytics-frontend) and the rage-analytics-backend module.

Start by checking out the [A2 delpoyment guide](https://github.com/e-ucm/a2/wiki/Deployment) and follow the instructions described there.

You might also want to check out the [A2 contributing guide](https://github.com/e-ucm/a2/wiki/Contributing) if you're going to change the source code.

#### Analytics Backend Module ####

[rage-analytics-backend](https://github.com/e-ucm/rage-analytics-backend) is the backend for this module. Provides the main functionality required by this module (rage-analytics-frontend), but it needs to be connected with the [A2](https://github.com/e-ucm/a2) module as a registered application. Go to its [deployment guide](https://github.com/e-ucm/rage-analytics-backend/wiki/Deployment) page and follow the steps described there to start up the service. 

### Deployment commands ###

Now that you have A2 and Rage Analytics Backend up and running you can continue with the next steps.

Assuming you already have forked the repository on http://github.com/e-ucm/rage-analytics-frontend, you will need to open a console inside the cloned repository folder and run some commands.

Take a look at the [available scripts](https://github.com/e-ucm/rage-analytics-frontend/blob/master/package.json#L7) for a better understanding of the next commands.

#### Install ####

`npm install`

Will automatically download and install all the aditional [dependencies](https://github.com/e-ucm/rage-analytics-frontend/blob/master/package.json#L15) required by this module so that we can run it correctly.

#### Setup ####

`npm run fast-setup`

`fast-setup` will create the `config.js` and `config-test.js` files with this [default values](https://github.com/e-ucm/rage-analytics-frontend/blob/master/app/config-values.js). These files are required for launching and running tests, more info. can be found [here](https://github.com/e-ucm/rage-analytics-frontend/blob/master/app/config-values.js#L3).

You may also be interested into `npm run setup` for a CLI interactive step by step configuration of the default values.

If you are interested in a more advanced configuration process, you can manually create two files (`config.js` and `config-test.js`) with the following [content](https://github.com/e-ucm/rage-analytics-frontend/blob/master/app/config-example.js). Do this only if you know what you are configuring since this can create conflicts between the values of the two files, which will result into strange behaviors when launching the application or running the tests.

#### Test ####

`npm test`

It's a good practice to run this command before deploying the service. If every test has passed successfully you can follow with the next step (registering the application).

If you want to [contribute](https://github.com/e-ucm/rage-analytics-backend/wiki/Contributing) with pull requests you should always run this command prior to creating the pull request to assure that your changes haven't broken any tests. [Travis CI](https://travis-ci.org/e-ucm/rage-analytics-frontend) will automatically do this for you when the pull request is created. If the tests aren't passed successfully the pull request will not be considered ready and won't be accepted.

#### Start ####

`npm start`

Starts the service, check it out at http://localhost:3350/ (default running port). You can start using user interface to sign up with one of the different roles (student, teacher or developer) and start managing games and clases to generate some analytics dashboards (XXX needs its own wiki page).

Congratulations, you've finished deploying rage-analytics-frontend module!