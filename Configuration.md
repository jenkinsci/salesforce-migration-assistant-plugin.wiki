### Installation
* Install the plugin.
* There are some global configuration items that should be set.
    * Enter a Java regular expression to filter your repository for all your unmanaged package unit tests.
        * The default is ``.*[T|t]est.*``
    * Enter the Poll Wait value.
    * Enter the Max Poll value.
        * The default values for Poll Wait and Max Poll will allow a build to run for up to 100 minutes.
    * If you're behind a proxy, you can configure the settings for the proxy server, port, and authentication details
    under `Advanced...`

### Project Configuration
* Create a new job.
* Setup your Git SCM of choice.
* Add ``Salesforce Migration Assistant`` as a Build step.
    * Enter the username for the environment that you are deploying to.
    * Enter the password for the provided user.
    * Enter the security token for the user provided if the Salesforce org requires such.
    * Select the Salesforce instance type.
        * Support for Sandbox and Production orgs only.
    * Check whether you want SMA validate this build only.
    * Select the TestLevel that you would like the deployment to be set at.
    * If you are building a Pull Request, enter the name of the branch that is set as the base branch in the PR.

### Parameterized Builds
If you would like to manually override some of the aspects of builds, particularly on manual builds, you can set them via
specific parameters.
* `SMA_DEPLOY_ALL_METADATA`: A boolean parameter that forces manually triggered builds to deploy the entire repository contents.
* `SMA_PREVIOUS_COMMIT_OVERRIDE`: A String parameter that allows manually triggered builds to be "diffed" against a particular commit
in your repository.
