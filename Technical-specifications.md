# Technical constraints

## Installation environment
* The application can be installed locally or in a remote server.
* The application can be installed on Windows, OS X and Linux.
* The local installation must be easy to setup (double click installer) even for a non technical person.

## Data
* Data must be persist locally in an embedded database
* Data must be queryable with a full text search

# Architecture

# Frontend

* [Angular2](https://angular.io/)
* [Materialize css](http://materializecss.com/)

# Backend

##Technologies used for back-end

* Java 1.8
* Spring Boot
* Spring MVC (Webservice, Jackson ...)
* Spring Data (HibernateSearch, Jpa ...)
* H2 (Embedded database ...)
* Lucene (Search engine)
* Maven

##Technologies used for back-end security

* Spring security

# Quality assurance

## Unit testing
The objective is to attain 70% of code coverage on unit testing. All public method and input web services shall be tested.

## Code style
The Angular2 subproject must respect official [Angular2 guideline](https://angular.io/styleguide). The Spring subproject must respect the [Spring Framework Code Style](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-Code-Style). To avoid some particular cases, a 2% error margin is allowed.

## Tools

### Linters

* Angular2 subproject : [TSLint](https://palantir.github.io/tslint/) + [codelyzer](https://github.com/mgechev/codelyzer)
* Spring subproject : [Checkstyle](http://checkstyle.sourceforge.net/) + [spring-boot rules](https://github.com/spring-projects/spring-boot/blob/master/spring-boot-parent/src/checkstyle/checkstyle.xml)

### Control

* Travis CI
* Coveralls