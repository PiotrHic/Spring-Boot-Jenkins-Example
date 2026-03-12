# Spring Boot + Jenkins CI Example

Simple example project showing how to build and test a **Spring Boot application using a Jenkins pipeline**.

The project contains a minimal REST controller and a basic CI pipeline defined in a Jenkinsfile.

---

## Project Purpose

This repository was created as a learning exercise to understand:

* how to build a Spring Boot application
* how Jenkins pipelines work
* how to automate builds and tests

---

## Tech Stack

* Java
* Spring Boot
* Maven
* Jenkins
* Git

---

## Application

The application contains a very simple REST controller with one endpoint.

Example endpoint:

GET /

Response example:

Hello from Spring Boot!

---

## Jenkins Pipeline

The CI pipeline is defined in the `Jenkinsfile`.

It contains two stages:

1. **Build**

    * builds the application using Maven

2. **Test**

    * runs unit tests

Pipeline definition:

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps {
                sh './mvnw clean package'
            }
        }
        stage('Test') {
            steps {
                sh './mvnw test'
            }
        }
    }
}
```

---

## Running the Application

Clone the repository:

```bash
git clone https://github.com/PiotrHic/Spring-Boot-Jenkins-Example.git
cd Spring-Boot-Jenkins-Example
```

Run the application:

```bash
./mvnw spring-boot:run
```

The application will start at:

http://localhost:8080

---

## Repository

GitHub repository:

https://github.com/PiotrHic/Spring-Boot-Jenkins-Example

---

## Future Improvements

Possible next steps:

* add Docker support
* extend Jenkins pipeline
* add more endpoints
* deploy the application automatically
