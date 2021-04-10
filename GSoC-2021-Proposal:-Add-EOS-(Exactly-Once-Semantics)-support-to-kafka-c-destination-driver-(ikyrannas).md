# GSoC 2021 Proposal: Add EOS (Exactly Once Semantics) support to kafka-c destination driver (ikyrannas)


# Brief description

The goal is to extend kafka-c destination driver with EOS by using the
transactional producer API. Kafka destination uses librdkafka and
librdkafka supports Transactions from v1.4.0. The relevant work includes
implementing new test cases, modifying the existing kafka destination
driver and documenting the created functionality. This project is
related to issue #3614.

# Benefits for the project
The project will gain reliability on the kafka-c destination driver,
guaranteeing that every message will be delivered once and only once,
avoiding data loss and unwanted redundancy.
Syslog-ng kafka destination driver currently does not support "Exactly
Once Semantics" (EOS). This may be troubling for the user because some
messages may be lost and not been sent (while occured) or sent more than
once without occurring multiple times. This may lead the user to lose
some important event or make a wrong judgement call. Furthermore,
enabling EOS removes the complexity of manually retrying to send the
message in the code.

Some relevant use cases may be:
- Event not delivered - the producer does not wait to commit and
connection breaks down: Suppose there is a brute force/dictionary ssh
attack and the number of tries exceeds a threshold number the system
administrator has set in order to be alarmed. If the log gets lost and
is not delivered to the broker, the administrator will not proceed to
his mitigation plans.
- Event delivered more than once - network connection breaks down just
before the broker sends the acknowledgement to the producer: Suppose
there is an exposed REST API and there is a request for which the
response is 400 (Bad request). The request itself is not malevolent but
the message is delivered many times so the system administrator (or an
automated tool) supposes it is an attack and adds a firewall rule to
prohibit these requests in the future. This may lead the provider of the
service to lose some clients.

I have used open source software for over a decade. I have acquired
skills and matured professionally by using community tools so much so
that I feel the obligation to give back to those tools and work further
on my skills by contributing rather than using. Consequently I feel this
is a first class opportunity to get introduced and incorporated in the
open source community seeking to contribute for the long term.

Furthermore, as a DevOps engineer with regular engagement in system
administration duties, I have used tools to monitor remote devices,
manage centralized logs and perform intrusion detection based on them
(mostly in real time). I have used syslog client-server structures,
dedicated agents running on clients (ossec-wazuh) and pipelines with
Filebeat-Kafka-Spring Boot connector-Elasticsearch-Kibana to stream,
transform, store, create visualizations and alerting based on logs.
Facing different constraints from the monitored devices (e.g. IoT) it
would be beneficial for me to be able to conform to requirements with a
relevant tool such as syslog-ng.

Working on my PhD thesis I engage in mitigation using techniques with
SDN and NFV. To this effort, receiving logs once and only once is
critical for running automatic mitigation pipelines.

# Goal of the project

The goal of the project is to provide support for exactly once semantics
by the kafka destination driver.

**Definition of done:**
The project is ready and successful when the kafka destination driver
can be configured to use exactly once semantics, all tests pass and the
documentation about it is complete.

The configuration for the kafka destination driver with EOS enabled
would be:
```
source s_system {
   system();
};

destination d_kafka {
   channel {
     rewrite {
       set("${HOST}"    value(".eventv1.host"));
       set("1"          value(".eventv1.@version"));
       set("${ISODATE}" value(".eventv1.@timestamp")
condition("${.eventv1.@timestamp}" eq ""));
       set("${MESSAGE}" value(".eventv1.message")
condition("${.eventv1.message}" eq ""));
       set("${MSG}"     value(".eventv1.message")
condition("${.eventv1.message}" eq ""));
       set("generic"    value(".eventv1.type")
condition("${.eventv1.type}" eq ""));
     };
     destination {
       kafka-c(config(metadata.broker.list("localhost:9092")
                        queue.buffering.max.ms("1000")
                        transactional.id("example-transactional-id"))
             topic("test")
             message("$(format-json --key .eventv1.* --rekey .eventv1.*
--shift 9)"));
     };
   };
};

log {
   source(s_system);
   destination(d_kafka);
};
```

**Extra effort:**

I would like to contribute with an extra effort and deliver
functionality relevant to the authentication-authorization features
supported by Kafka and the librdkafka, namely SSL and SASL
(GSSAPI/Kerberos/SSPI, PLAIN, SCRAM, OAUTHBEARER).

Although simple Kafka configuration is already compelling for
on-premises infrastructures, there are many use cases that the Kafka
brokers are in the cloud and the messages need to pass through the
network. In that case encryption and authentication is critical.
Currently SSL and SASL configuration is missing sufficient tests and I would
like to contribute to testing, documentation and production of examples of configuration for the novice user of syslog-ng.

For example, the configuration for the kafka destination driver with SSL
authentication enabled could be:

```
...
kafka-c(config(metadata.broker.list("localhost:9092")
                        queue.buffering.max.ms("1000")
                        security.protocol=ssl
                        ssl.ca.location=ca-cert
ssl.certificate.location=client_syslogng_client.pem
                        ssl.key.location=client_syslogng_client.key
                        ssl.key.password=changeme)
         topic("test")
         message("$(format-json --key .eventv1.* --rekey .eventv1.*
--shift 9)"));
...
```

# Knowledge areas

The knowledge areas required for this project include Kafka flows
(protocol, semantics, etc.), familiarity with C and librdkafka. Having
worked extensively with Kafka, both by setting up and administering a
kafka cluster and creating producers, consumers and streams I am very
familiar with the Kafka ecosystem.

On the other hand, although I have been working extensively with C for 5
years I have not been writing in C for 3 years now, so I started working
on it already and I will be up to speed before the evaluation period.

# Time schedule

## Pre-coding period

Getting set up with the project. Getting familiar with the coding styles
and conventions used throughout the project. Keep in touch with the mail
list to be in sync with the team.

Create docker-compose files for setting up Kafka with different
configurations (EOS, optionally SSL, SASL_SSL, etc.) with ease.

Set up containers to use as dedicated environments in development with
different configurations depending on the goal, making use of
balabit/syslog-ng-dev image.

### Week 1 (7 June - 13 June)

Define changes in kafka-grammar.ym to make EOS configuration work and
change kafka-parser.c to conform to the changes.

### Week 2 (14 June - 20 June)

Write tests for the kafka-dest-worker.c functionality to help during
refactoring.

### Week 3 (21 June - 27 June)

Write tests for the kafka-dest-driver.c functionality to help during
refactoring

### Week 4 (28 June - 4 July) & Week 5 (5 July - 11 July)

Refactor kafka-dest-worker.c to account for EOS configuration and avoid
duplicate messages, refactoring the tests produced first, without
affecting the kafka-dest-driver.c functionality wherever possible.

### Week 6 (12 July - 18 July) & Week 7 (19 July - 25 July)

Refactor kafka-dest-driver.c to use EOS and the new kafka-dest-worker.h
functionality when EOS is enabled.

### Week 8 (26 July - 1 August)

Write integration tests to cover EOS functionality. Provide examples
using docker-compose.yml for easier validation.

### Week 9 (2 August - 8 August)

Communicate with the team to get feedback, refactor and add tests if
needed, conform to the requirements and submit a pull request to be
evaluated.

### Week 10 (9 August - 15 August)

Document thoroughly the new functionality. Provide sufficient example
configuration, development setups and end to end use cases to be easier
to setup and test in the future.

# About me

I have no plans to leave either for vacation or job. I will be dedicated to the project for the whole ten-week period. After the GSoC period ends I plan to continue contributing for the syslong-ng community both on the topic discussed in the project as well as the other parts of the codebase.

## Employment history

### November 2019 - Present: DevOps engineer at ITML

- Design and implementation of scalable, highly available components for
new and existing services using virtualization, containerization,
container orchestration. Setup and administration of cloud solutions
such as Kubernetes, Kafka, Spark on Kubernetes.
- Design and implementation of machine learning pipelines with Kafka
Stream API and Spark's MLlib.
- System administration and monitoring with configuration management tools.
- Regular participation in the coding sprints for the development of
microservice solutions using Spring Boot and ReactJS.

**Technologies:** Docker, Kubernetes, Kafka, Spark, Ansible, Jenkins,
Spring Boot, Django, Elastic stack, MariaDB, MongoDB, InfluxDB,
Prometheus, Grafana.

### November 2018 - November 2019: Fullstack Software engineer at
Intracom-Telecom

- Design and development of a unified platform of the internet of things.
Responsibilities extended from integrating devices and manipulating
measurements (past and real-time) to designing and implementing REST
APIs and dashboards.

**Technologies:** Java (Spring Boot), OAuth2, RabbitMQ, Elastic stack,
MariaDB, MongoDB, InfluxDB, Grafana, Prometheus, Docker.

## Education

### 2020 - Present: PhD at Harokopio University of Athens

Analysis of encrypted network traffic with machine learning techniques
for anomaly detection and mitigation with SDN and NFV.

### 2011-2018: National Technical University of Athens

Integrated Master in Electrical and Computer engineering

*Graduated with 8.22/10*

### 2<sup>nd</sup> General High School of Chalkis

*Graduated with 19.5/20*

### Contact Info
Email: iliaskyrannas@gmail.com

GitHub: https://github.com/ikyrannas