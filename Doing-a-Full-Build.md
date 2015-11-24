Our **build system** runs
* Apache Maven http://maven.apache.org/ _(You must have maven installed on your system. See maven site for details!)_
* with Tycho http://www.eclipse.org/tycho/

Our **build related projects** are in the _"releng"_ folder, where
* _"hu.elte.txtuml.parent"_ is the main maven project which
  * contains all settings and configuration
  * includes all sub-projects into the build
* _"hu.elte.txtuml.target"_ has our target platform definitions for
  * _"mirrors"_: use fast mirrors when developing
  * _"release"_: use the original update sites when releasing

In order to do a **full build** using mirrors and running all unit tests

    cd [...]/releng/hu.elte.txtuml.parent
    mvn clean verify

To do a **release build** using original update sites and running unit- and integration tests

    mvn clean verify -P release

**Tests** should reside in
* _"UnitTests"_ named classes for unit tests (instead of _"AllTests"_)
* _"IntegrationTests"_ named classes for integration tests
