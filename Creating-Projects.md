### Creating a Plug-in Project
* Create a plug-in project in Eclipse the usual way in the _"plugins"_ folder
* Ensure the manifest contains the same version number as other projects, including the _".qualifier"_ suffix
* Convert the project into a Maven project using the project's context menu _"Configure" -> "Convert to Maven Project"_
* Edit the generated _"pom.xml"_ as follows

>     <project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
>            xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
>             <modelVersion>4.0.0</modelVersion>
> 
>             <artifactId>[PROJECT_NAME]</artifactId>
>             <packaging>eclipse-plugin</packaging>
> 
>             <parent>
>                     <groupId>hu.elte.txtuml</groupId>
>                     <artifactId>hu.elte.txtuml.parent</artifactId>
>                     <version>[VERSION_NUMBER]-SNAPSHOT</version>
>                     <relativePath>../../releng/hu.elte.txtuml.parent/pom.xml</relativePath>
>             </parent>
>     </project>

where [PROJECT_NAME] and [VERSION_NUMBER] must be replaced according to the actual values. Note that the [PROJECT_NAME] must start with _"hu.elte.txtuml."_
* When a project utilizes Xtend paste this snippet into the build file

>     <build>
>             <!-- enable Xtend -->
>             <plugins>
>                     <plugin>
>                             <groupId>org.codehaus.mojo</groupId>
>                             <artifactId>build-helper-maven-plugin</artifactId>
>                     </plugin>
>                     <plugin>
>                             <groupId>org.apache.maven.plugins</groupId>
>                             <artifactId>maven-clean-plugin</artifactId>
>                     </plugin>
>                     <plugin>
>     	                      <groupId>org.eclipse.xtend</groupId>
>                             <artifactId>xtend-maven-plugin</artifactId>
>                     </plugin>
>             </plugins>
>     </build>

* For the special example of how to configure Xtext code generation see _"hu.elte.txtuml.xtxtuml"_ project!

* Register the project in the main build (parent) project's _"pom.xml"_

>     <!-- the modules that shall be built together in one reactor -->
>     <modules>
>     [...]
>             <module>../../plugins/hu.elte.txtuml.[PROJECT_NAME]/pom.xml</module>
>     [...]
>     </modules>

### Creating a Test Project
Test projects should be created as **Plug-in Fragment Projects** under _"tests"_ folder
and their names must be suffixed with _".tests"_.
The test classes should be placed into the same package as the tested classes as it provides access to package-private resources.
To integrate a test project into a build, follow exactly the same steps as described above for a normal project.

After test case classes are written, create a test runner class named _"UnitTests"_ which looks like:

>     package [PACKAGE_NAME];
>     
>     import org.junit.runner.RunWith;
>     import org.junit.runners.Suite;
>     import org.junit.runners.Suite.SuiteClasses;
>     
>     @RunWith(Suite.class)
>     @SuiteClasses({ [TEST_CLASSES] })
>     public class UnitTests {
>     }

where [PACKAGE_NAME] and [TEST_CLASSES] have to be replaced with their actual values.

For integration tests use the class name _"IntegrationTests"_ (will only be run on release builds)
