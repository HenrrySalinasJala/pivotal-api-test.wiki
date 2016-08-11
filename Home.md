## Create a basic continuous integration structure using jenkins in windows

[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_39_01-api%20pivotal%20%5BJenkins%5D.png|alt=basic continuous integration structure]]

The purpose of this example is show how to configure some jobs in jenkins in order to meet the required continuous integration activities, In fact configure the jobs properly as you will notice along this document is really easy, okay lets go with the required tools:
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
There are two ways to run jenkins in our envirement, installing it as a service through its .msi file or launching its .war file through a console; in this example we will use the .war file that can be downloaded from the [jenkins web site](https://jenkins.io/).
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-11%2016_56_17-Jenkins.png|alt=jenkins download war file]]

###Jenkins job settings
On Jenkins dashboard create a new freestyle job, Jenkins->New Item:
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_40_23-New%20Item%20%5BJenkins%5D.png|alt=create a new freestyle job]]

Gradle works with some code in order to build it therefore we should specify the project source code, for that go to **Source Code Management** section and fill the required values:
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_47_05-api%20code%20Config%20%5BJenkins%5D.png|alt=specifying the source code]]

Avoid unstable builds are the first task in a continuous integration cycle, therefore we should add a **build step** in order to invoke a gradle script.
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_47_57-api%20code%20Config%20%5BJenkins%5D.png|alt=invoke a gradle script]]

Gradle has many task to build and check the code and execute test (run *gradle tasks* in a console to verify it), add ***CompileJava CompileTestJava*** just to build the source code and know if there are some issue with the build.
[[https://github.com/HenrrySalinasJala/resources/blob/jenkins/jenkins/2016-08-02%2009_48_17-api%20code%20Config%20%5BJenkins%5D.png|alt=invoke a gradle script]]











