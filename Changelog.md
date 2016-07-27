#### -> 2.2.2
* Fix issue where production deployments that did not contain Apex components would fail. [[Issue #5](https://github.com/jenkinsci/salesforce-migration-assistant-plugin/issues/5)]
* Fix issue with saving System Configuration with empty Proxy Port setting. [[JENKINS-36949](https://issues.jenkins-ci.org/browse/JENKINS-36949)]

#### -> 2.2.1
* Remove unnecessary plugin dependencies.

#### -> 2.2.0
* Refactor Pull Request support to be less dependent on third party plugins.

#### -> 2.1.3
* Fix issues with ghprb support.

#### -> 2.1.2
* Prepare repository for jenkins-ci hosting.

#### -> 2.1.1
* Add support for proxy configurations.
* Require Jenkins v1.579.
* Bug fixes.

#### -> 2.1
* Add support for GitHub Pull Request Builder plugin.
* Add rollback zip generation support.
  * Was removed in previous release.
* Bug fixes.

#### -> 2.0
* Redesign of entire plugin.
* Plugin now uses the Salesforce Metadata API for deploying changes to an environment.
* Add support for TestLevels in deployments.
* Bug fixes.

#### -> 1.1.2
* Add support for overriding the previous commit sha and to force an initial build.
* Add support for parameter-izing said overrides.
    * `SMA_FORCE_INITIAL_BUILD` -> Boolean
    * `SMA_SHA_OVERRIDE` -> String
* Bug fixes.

#### -> 1.1.1
* Add global configuration for max poll, poll wait, and test regex.
* Add help text
* Add username, password, and server url to dynamically generated build.xml

#### -> 1.1
* Rename plugin
* Generate an Ant build.xml file
* Run unit tests for default namespace code i.e. no managed package tests

#### -> 1.0
* Initial Release
* Generate manifest package file based on git-diffs
* Generate a rollback package based on what was deployed/deleted/modified
* Create a deployment package in the job's workspace
* Create an updated version of package.xml if necessary
* Allow user to force initial build/commit behavior for a job at will
* Support for Metadata API v29.0
