Information about project's local deploy server
# Overview
Local deploy server is a Node.js application which is responsible for fetching,building,running tests and running (deploying) applications.It can be either standalone or controlled from central server.

# Specifications
## Work with git repositories
Deploy server uses nodegit to work with git repos.
## Running
Deploy server has 2 running modes: standalone and central-controlled, the later is default.
### Central-controlled
To bind deploy server with required central, later provides URL which must be passed as command-line argument on launch.
### Standalone
To run deploy server as standalone application, it must be launched with standalone mode command-line argument or config entry, information about git repo to deploy from (url, branch, credentials or ssh key if required) either via command-line interface or config.
### Config and command-line args
.config.json is default config file name.All the key names are same as for command-line arguments.Command-line arguments override config entries.Info about local deploys (only for centered mode) is stored in .deploys.json
## Deploy process
### Repository requirements
Deploy server uses _.deploy.json_**(?)** file, where information about project's language, optional dependency installation, build,test,run commands and variables is provided.There are default commands for supported languages, for unsupported it's possible to write your own commands.
### Deploy triggering
In case of central-controlled mode, commands for deploy are passed from central server through RPC.Standalone instances can either use timer to check repo for updates or trigger on webhooks.
### Performing deploy
When deploy starts, server performs git fetch to retrieve code updates.Next,it takes deploy config from repository and performs dependency installation, build, runs tests and launches application.
## Logging
### Deploy logs
Each deploy stage is loggged, including stage name, command, required time and commands' stdout.
### Application logs
Deploy server can pipe applications' stdout and stderr to files and\or central-server over RPC.
## RPC
Deploy server connects to central using [metarhia-jstp](https://github.com/metarhia/jstp) RPC. The communication is two-way, so central server can initiate deploy, change configuration and retrieve status on it's will, and can also retrieve events from deploy server for real-time status notification.
### Authorization
Deploy server uses jstp's login authorization for central server connection.If connection is impossible because of auth error, deploy server panics.
### Connection loss
When connection is lost, jstp automatically **(?)** reestablishes it so deploy server can always be online.
## Config
.config.json.Fields:
* path - for standalone only - path to supervised deploy
* time - for standalone only - time interval (in minutes) to check remote repo for updates
* mode - standalone or centered
* jstpUrl - for centered only - jstp url for central server connection
## Deploy config
Must be named .deploy.json and located in repo's root.Fields:
* language - projects language.Used to load default language config, overridden by deploy config
* build - build command.Must return 0 exit code on success
* test - test command
* start - start command