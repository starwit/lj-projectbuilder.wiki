![screenshot project builder](https://wp.starwit.de/wp-content/uploads/2016/10/projectbuilder.png)

## Motivation
Creating modern software always requires a number of things to do. One of these things is to persist data and to access persisted data. Finally the data should be presented in a userfriendly manner.

Yet still a lot of boiler plate code needs to be written and creating JEE application quickly remains a challenge. Therefore approach described in this article shall provide a guide in how to setup an architecture implementing persistence and a RESTful interface layer. To do that properly a (reusable) pattern of inheritance + generic data types is proposed. This (yet unnamed) pattern is applied in persistence, Enterprise Java Beans and in RESTful web service implementation and therefore proved to be quite flexible.

A fully working example application of this pattern can be found here. Besides using described pattern it also contains an Javascript based client application that serves a UI to the Java based back end. This rigorous separation of UI is also intended as it helps to demonstrate architecture approach without mixing with UI issues.

## Prequisites

To start the software, the following stuff have to be installed:

* Java 8 JDK or higher
* Maven 3.0.5 or higher
* ant 1.9.3 or higher

## Start Project Builder

You can build and start the Project Builder in only three steps:

1. Clone [Lirejarp Project Builder](https://github.com/witchpou/lj-projectbuilder) with git clone https://github.com/witchpou/lj-projectbuilder
2. go to directory lj-projectbuilder/ljprojectbuilder and open command line
3. execute `ant setup_project` on commandline

Hence, Project Builder can be reached under http://localhost:8081/ljprojectbuilder/.
