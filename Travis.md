## What is TravicCI?
A service used to build and test projects that are hosted on GitHub. It automatically attempts to build the project whenever there is a commit. Scripts and commands can also be executed during this.

Set up tutorial can be found [here](https://docs.travis-ci.com/user/tutorial/)

## .travis.yml
- Language and rvm must be specicfied
- Any commands need to go under `script`
- Dependencies are install automatically from the Gemfile

### Deploy to Heroku
- Deployment documentation can be found [here](https://docs.travis-ci.com/user/deployment/heroku/)
- Deployment occurs after a successful build

### Set up Database
- Documentation can be found [here](https://docs.travis-ci.com/user/database-setup/#postgresql)
