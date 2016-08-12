## Create a basic continuous integration structure using jenkins on Windows

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_39_01-api%20pivotal%20%5BJenkins%5D.png|alt=basic continuous integration structure]]

The purpose of this example is to show how to configure some jobs on Jenkins in order to meet the required continuous integration activities, In fact, configuring the jobs properly as you will notice along this document is really easy.

Required tools:

1. [Jenkins](https://jenkins.io/).
  1. [Copy Artifact Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Copy+Artifact+Plugin), Adds a build step to copy artifacts from another project
  2. [Delivery Pipeline Plugin](https://wiki.jenkins-ci.org/display/JENKINS/Delivery+Pipeline+Plugin), This plugin visualize Delivery Pipelines (Jobs with upstream/downstream dependencies)
  3. [Gradle plugin](http://wiki.jenkins-ci.org/display/JENKINS/Gradle+Plugin), This plugin allows Jenkins to invoke Gradle build scripts directly. 
  4. [SonarQube Plugin](http://redirect.sonarsource.com/plugins/jenkins.html), This plugin allows an easy integration of SonarQube, the open source platform for Continuous Inspection of code quality.
  5. [Cucumber-jvm reports](https://github.com/jenkinsci/cucumber-reports-plugin), This project provides pretty html reports for Cucumber. It works by generating html from the cucumber json report formatter. So can be used anywhere a json report is generated. Current use is in the cucumber jenkins plugin and a maven mojo to generate the same report from mvn command line when running locally.
2. [SonarQube](http://www.sonarqube.org/), open platform to manage code quality ~~code review~~.
3. [Gradle](https://gradle.org/), a open source build automation system for continuous delivery.
4. Tool & jenkins settings

###Jenkins:
There are two ways to run jenkins on our envirement, installing it as a service through its .msi file or launching its .war file through a console; in this example we will use the .war file that can be downloaded from the [jenkins web site](https://jenkins.io/).
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-11%2016_56_17-Jenkins.png|alt=jenkins download war file]]

once downloaded launch Jenkins typing java -jar jenkins.war in a command line:

```
java -jar jenkins.war
```

###Jenkins job settings
On Jenkins dashboard create a new freestyle job, Jenkins->New Item:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_40_23-New%20Item%20%5BJenkins%5D.png|alt=create a new freestyle job]]

Gradle works with some code in order to build it. Therefore, we should specify the project source code, for that go to **Source Code Management** section and fill in the required values:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_47_05-api%20code%20Config%20%5BJenkins%5D.png|alt=specifying the source code]]

Avoid unstable builds are the first task in a continuous integration cycle, therefore we should add a **build step** in order to invoke a gradle script.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_47_57-api%20code%20Config%20%5BJenkins%5D.png|alt=invoke a gradle script]]

Gradle has many task to build and check the code and execute the test (run *gradle tasks* in a console to verify it), add ***CompileJava CompileTestJava*** just to build the source code and know if there are some issue with the build.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_48_17-api%20code%20Config%20%5BJenkins%5D.png|alt=invoke a gradle script]]

Add a **Post-build action**, after a successful build verification, the source code should be saved and used for the subsequent jobs, that was the way in which the Copy Artifact Plugin was installed:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_48_54-api%20code%20Config%20%5BJenkins%5D.png|alt=archive artifacts]]

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_49_39-api%20code%20Config%20%5BJenkins%5D.png|alt=post build action parameters]]

Add subsequent jobs, after the successful execution of the main job which have no issues in the build process; it is time to create a job that will verify the basic functionality of our code through execution of a smoke test, for that purpose we should specify a build trigger to execute this job after the last job(**api code**).

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_52_03-New%20Item%20%5BJenkins%5D.png|alt=creating a new job]]

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_52_34-api%20smoke%20Config%20%5BJenkins%5D.png|alt=configure a jenkins build trigger]]

Add build steps to copy the artifacts from the **api code** job and then execute the test through execution of a gradle command.

*Add build step to copy artifacts from the api code project*
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_53_00-api%20smoke%20Config%20%5BJenkins%5D.png|alt=add build step to copy artifacts from ui code project]]

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_53_16-api%20smoke%20Config%20%5BJenkins%5D.png|alt=parameters to copy artifacts from ui code project]]

*Add build step to execute windows batch command*
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_53_49-api%20smoke%20Config%20%5BJenkins%5D.png|alt=Add build step to execute windows batch command]]

Here, when you are specifying the command to launch the test, you need to be careful with the spaces between the parameters and the values in order to avoid issues with the command execution.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_54_33-api%20smoke%20Config%20%5BJenkins%5D.png|alt=Add build step to execute windows batch command]]


Depending on what kind of test framework you are using (Cucumber,testNG, or other), the report plugin and its configurations steps will possibly change; in this case we are going to use Cucumber and perform the following step for its report generation.
Add a post build action with:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_55_23-api%20smoke%20Config%20%5BJenkins%5D.png|alt=Adding a post build action in order to generate a cucumber report]]

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_55_44-api%20smoke%20Config%20%5BJenkins%5D.png|alt=Adding a post build action in order to generate a cucumber report]]

The report will be generated after every  test build execution.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-11%2018_44_17-Cucumber-JVM%20Html%20Reports%20(no%2030)%20-%20Features%20Overview.png|alt=Cucumber report results]]

Add subsequent jobs, after the successful execution of the main job which had no issues in the build process, it is time to create a job that will scan the code in order to check if there are some breaches to the ~~java~~ code standards.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_58_23-New%20Item%20%5BJenkins%5D.png|alt=Sonar project]]

First configure the **build trigger** to execute the job after the **api code** execution and then prepare the **Build environment** so that the sonar scanner task can begin.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-11%2018_50_50-api%20sonar%20Config%20%5BJenkins%5D.png|alt=Sonar environment settings]]

Add a build step in order to execute the sonarQube scanner,but  before doing that, you must make sure that the **sonar-project.properties** file exists in the project root path.

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_00_36-api%20sonar%20Config%20%5BJenkins%5D.png|alt=SonarQube step ]]

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_00_49-api%20sonar%20Config%20%5BJenkins%5D.png|alt=SonarQube step parameters ]]

Notice the following after saving the job:
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_57_39-api%20sonar%20%5BJenkins%5D.png|alt=SonarQube step parameters ]]

**The rest of the jobs follow almost the same configurations.**

###The pipeline
The delivery pipeline, This plugin visualize Delivery Pipelines (Jobs with upstream/downstream dependencies), so let's to configure the pipeline, on the Jenkins dashboard page:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_03_27-api%20pivotal%20%5BJenkins%5D.png|alt=Creating the pipeline]]

Give a name to the pipeline and fill/check the following options, take in account that most of these parameters are optional:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_04_58-Edit%20View%20%5BJenkins%5D.png|alt=pipeline options]]
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_05_18-Edit%20View%20%5BJenkins%5D.png|alt=pipeline options]]

###Tool & jenkins settings

Jenkins system configuration section:
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_01_48-Configure%20System%20%5BJenkins%5D.png|alt=Jenkins-System settings ]]

Settings to use SonarQube 

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2010_02_28-Configure%20System%20%5BJenkins%5D.png|alt=SonarQube system settings]]

Jenkins global tool configuration section:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_56_37-Program%20Manager.png|alt=global tool configuration]]

Git settings[optional] & Gradle tool settings:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_58_59-Global%20Tool%20Configuration%20%5BJenkins%5D.png|alt=gradle setings]]

SonarQube settings:

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_59_24-Global%20Tool%20Configuration%20%5BJenkins%5D.png|alt=gradle setings]]
