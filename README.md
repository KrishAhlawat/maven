# Maven + Jenkins CI/CD Project

This is a beginner-friendly Java Maven project designed for CI/CD practice with Jenkins.

The project includes:
- A Java application with a main method and a business method.
- Unit tests using JUnit.
- A Maven build that compiles code, runs tests, and creates a JAR.
- A Jenkins declarative pipeline for CI stages.

## Project Purpose

Use this repository to practice a standard Java CI pipeline:
1. Checkout source code
2. Compile application code
3. Run automated tests
4. Package a JAR artifact
5. Archive build artifacts in Jenkins

## Project Structure

project-root/
|-- pom.xml
|-- Jenkinsfile
|-- README.md
|-- .gitignore
`-- src/
	|-- main/java/com/example/App.java
	`-- test/java/com/example/AppTest.java

## Run Locally

Prerequisites:
- Java 17 installed
- Maven installed

Commands:

```bash
mvn clean install
```

Expected output includes lines similar to:
- Compiling 1 source file
- Running com.example.AppTest
- Tests run: 1, Failures: 0
- Building jar
- BUILD SUCCESS

Run the application after building:

```bash
java -cp target/maven-jenkins-demo-1.0.0.jar com.example.App
```

## Jenkins Configuration

1. Install Jenkins and required plugins:
- Pipeline
- Git
- Maven Integration

2. Configure global tools in Jenkins:
- Maven installation named Maven3
- JDK installation named JDK17

3. Create a Pipeline job:
- Point it to this repository
- Set Pipeline script from SCM
- Use the Jenkinsfile in the repository root

4. Run the pipeline. It will execute these stages:
- Checkout
- Build (mvn clean compile)
- Test (mvn test)
- Package (mvn package)
- Archive Artifacts (target/*.jar)