# Maven

Maven is very useful tool to build Java applications and to manage dependencies. We can establish new Maven project ourselves, but Maven has mechanism of creating projects from archetypes included.

Let's start with checking if me have Maven installed. Open application ```cmd.exe``` and type

```
mvn -v
```

If no error appears, you have Maven installed properly. If you obtain error, follow instruction [here](https://maven.apache.org/).

If you have Maven installed. We can proceed to the next step. We can create proper Maven project using one command in command line:

```
mvn archetype:generate 
   -DgroupId=1
   -DartifactId=2
   -DarchetypeArtifactId=3
   -DinteractiveMode=false
```

In place of ```1``` you should insert the packaging of your project. Usually the packaging is inverse of company's domain. For example, the company's domain is: ```acme.org.eu```, then packaging of its software usually looks: ```eu.org.acme```.

In place of ```2``` you should insert the name of project.

In place of ```3``` you should insert one of archetype's id. List of some of possibilities can be obtained [here](https://maven.apache.org/archetypes/). In the beginning we will use archetype called ```maven-archetype-quickstart```. We can treat archetypes as templates for our projects. 

If I execute command:

```
> mvn archetype:generate \\
-DgroupId=pl.edu.bogdan \\
-DartifactId=TestProject \\
-DarchetypeArtifactId=maven-archetype-quickstart 
-DinteractiveMode=false
```

I obtain a new directory called ```TestProject``` with a structure:
```
<full path>\TESTPROJECT
└───src
    ├───main
    │   └───java
    │       └───pl
    │           └───edu
    │               └───bogdan
    └───test
        └───java
            └───pl
                └───edu
                    └───bogdan
```

The most important file is ```pom.xml```. Its content is:
```xml
<project xmlns="http://maven.apache.org/POM/4.0.0" xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
  xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/maven-v4_0_0.xsd">
  <modelVersion>4.0.0</modelVersion>
  <groupId>pl.edu.bogdan</groupId>
  <artifactId>TestProject</artifactId>
  <packaging>jar</packaging>
  <version>1.0-SNAPSHOT</version>
  <name>TestProject</name>
  <url>http://maven.apache.org</url>
  <dependencies>
    <dependency>
      <groupId>junit</groupId>
      <artifactId>junit</artifactId>
      <version>3.8.1</version>
      <scope>test</scope>
    </dependency>
  </dependencies>
</project>
```

As we can see there is tag ```dependencies``` which contains information about libraries our project needs. Now, there is one dependency to ```JUnit``` library - this library is used to create tests (we will learn about it later).

One of the biggest advantages of Maven is that it downloads correct libraries and uses it despite of platform where used. It means that our library is always built in the same way we defined it. 

Maven should be run in the location of ```pom.xml`` file. According to [documentation](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html) Maven builds our apps in following phases:

1. ```validate```
2. ```compile```
3. ```test```
4. ```package```
5. ```verify```
6. ```install```
7. ```deploy```

Running Maven you can choose on which goal you want to stop. For example command ```mvn package``` will validate, compile, test and package our app. There are some additional goals:

1. ```clean```
2. ```site```

We usually will run ```mvn install`` and sometimes we will use option ```-DskipTests```.

For more information you can check [here](http://www.mkyong.com/maven/how-to-create-a-java-project-with-maven/) and [here](https://maven.apache.org/guides/getting-started/maven-in-five-minutes.html). I used those sites while creating this document.

## Exercises

1. Create simple Maven project using command line
2. Check difference between ```package``` and ```install```

# Git

Git is one of the most popular version control system. One of the advantages of Git is that it can be used in distributed way, I mean there can be many servers which are synchronised with each other. We will not use many features of this tool. But I will create handouts for you and I will publish them on github.

We won't use git using command line. Every IDE has feature to use various number of version control systems. You need to know that git uses two kinds of repositories: ```local``` and ```remote```. As usual you ```commit``` your work, but commit is stored in local repository by default. You can send your commits to remote repository by ```push``` command and obtain data from remote repository by ```pull``` command. In fact you commit to specified branch, and you push and pull commits of specified branch. You can merge branches.

For more information go [here](https://git-scm.com/book/en/v1/Getting-Started) and [here](https://alistapart.com/article/get-started-with-git).

## Short overview of most common actions

## Exercises

1. Create repository
2. Checkout project from: ...

# Eclipse

I am using Eclipse Oxygen:

> Eclipse IDE for Java EE Developers

I will use this version whenever I want to show any screenshots and also during trainings.

