How to set up a grdle Project/Java & its Directory Structure & commands

***

refer
_https://www.tutorialspoint.com/gradle/gradle_installation.htm_


  * download/install         //set the GRADLE_HOME

*   gradle -v                //verify the gradle installation

*   build.gradle             //is compared to pom.xml in maven 


  Dependency Configurations:-
  Compile - The dependencies required to compile the production source of the project.

  Runtime - The dependencies required by the production classes at runtime. By default, also includes the compile time dependencies.


  Test Compile - The dependencies required to compile the test source of the project. By default, it includes compiled production classes and the compile time dependencies.

  Test Runtime - The dependencies required to run the tests. By default, it includes runtime and test compile dependencies.

  
  External Dependencies -This is a dependency on some files built outside on the current build, such as Maven central, or a corporate Maven or lvy repository, or a directory in the local file system.

  Repositories- A repository is just a collection of files, organized by group, name and version.

  Publishing Artifacts- published files are called artifacts
                        you do need to tell Gradle where to publish the artifacts.
                        You can achieve this by attaching repositories to the upload archives task as below

build.gradle
------------
apply plugin: 'maven'


uploadArchives {

   repositories {

      mavenDeployer {

         repository(url: "file://localhost/tmp/myRepo/")

      }
   }
}



**//To compile and execute a gradle Project**

> gradle tasks                   //all tasks Runnable By Gradle

> gradle assemble

> gradle build                 //Like mvn  install to build the Project(compile and make jar)

> gradle run                   //run the gradle project
