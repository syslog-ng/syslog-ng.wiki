# Project: Kafka source in Java

## Description of the Project

Syslog-ng application collects logs from the source. It is connected with Kafka but it is only possible to send messages to Kafka. For this project, it is aimed to add reading messages from the Kafka.

## Benefit of the Project

Apache Kafka is an open-source message broker project to provide a unified, high-throughput, low-latency platform for handling real-time data feeds. It would be good to have Kafka consumer support for syslog-ng because it’s one of the most popular distributed messaging systems.

## Goal of the Project
Goal of this project is reading log messages from Kafka. So, it will be possible to use Kafka as the queue between syslog-ng instances.

## Motivation

Last year, I worked on Apache Manifold CF project for Google Summer of Code 2015. I added Kafka output connector to this project. Therefore, I’m familiar with Kafka. Also, I have experience Java so I’m interested in this project. I would like to learn syslog-ng and be more experienced in Kafka. 

## Knowledge Area

* Familarity with Java
* Familarity with Kafka
* Familarity with Syslog-ng
* Bash, Git & Basic Linux knowledge

Except Syslog-ng, I experienced all of them. 

## Timeline

**April 22, 2016 - May 22, 2016 (Community Bonding Period)**

* Studying on syslog-ng
* Install syslog-ng & Kafka intances in Local machine
* Making development environment ready
* Go through existing syslog-ng modules
* Use syslog-ng with existing simple data source modules like csvparse and dbparser.

**May 23, 2016 - May 29, 2016 (Week 1)**

* Discussing with mentor about which Kafka version will be supported
* Discussing with mentor about which Kafka consumer library would be used
* Create kafka consumer module with required gradle configuration with library dependencies

**May 30, 2016 - June 5, 2016 (Week 2)**

* Implement Options class for required Kafka consumer properties using syslog-ng’s helper classes
* Write unit tests for these options

**June 6, 2016 - June 19, 2016 (Week 3-4)**

* Connection between consumer and Kafka with tests
* Start consuming messages from Kafka brokers
* Add multi-thread support for consuming messages in parallel
* Write tests for the consumer

**June 20 - 27, 2016 (Week 5)**

* Midterm evaluation of the project

**June 20, 2016 - July 17, 2016 (Week 5-6-7-8)**

* Integration of Kafka Consumer into syslog-ng
* Processing consumed messages
* Implementation of unit tests

**July 18, 2016 - August 14, 2016 (Week 9-10-11-12)**

* End-to-end testing
* Running several syslog-ng instances by connecting them through kafka
* Stress tests
* Bug fixes
* Making the code production ready
* Writing documentation

**August 15, 2016 - August 23, 2016 (Week 13)**

* Submit Final evaluation of the project

## Milestones

* Create kafka consumer module with required gradle configuration with dependency libraries
* Implement Options class for required Kafka consumer properties using syslog-ng’s helper classes
* Connection between consumer and Kafka
* Consuming messages with single/multi thread support
* Integration Kafka Consumer into syslog-ng
* Prepare for production

## Other Commitments

I might take one course in the Summer school (May 30, 2016 - July 22, 2016).

## About Me

I’m Tuğba Doğan. I’m first year master’s degree student of Computer Engineering Department in Bilkent University, Turkey. I got my BS degree in Computer Science from Bilkent University.
I participated Google Summer of Code last year. I implemented Apache Kafka output connector with unit and integration tests for Apache Manifold CF project from scratch.  You can find detailed explanation in my Github profile.

Link: https://github.com/tugbadogan/manifoldcf

## Contact Info

* **Name:** F. Tuğba Doğan
* **Email:** tugbadogan92@gmail.com
* **Github:** https://github.com/tugbadogan 
* **Linkedin:** http://www.linkedin.com/in/tugbadogan/
