# **Brief description**

Elasticsearch is an open source distributed, RESTful search and analytics engine capable of solving a growing number of use cases.Elasticsearch is gaining momentum as the ultimate destination for log messages. 

There are two major reasons for this:

* We can store arbitrary name-value pairs coming from structured logging or message parsing.
* We can use Kibana as a search and visualization interface.

## Logging to Elasticsearch the traditional way

Originally, we could only send logs to Elasticsearch via Logstash. But the problem with Logstash is that it is quite heavy-weight, as it requires Java to run, and most of it was written in Ruby. While the use of Ruby makes it easy to extend Logstash with new features, it uses too much resource to be used universally. It is not something to be installed on thousands of servers, virtual machines or containers.

The workaround for this problem is to use the different Beats data shippers, which are friendlier with resources. If you also need reliability and scalability, you also need buffering. For this purpose, we need an intermediate database or message broker: Beats and Logstash support Redis and Apache Kafka.

![](https://syslog-ng.com/blog/wp-content/uploads/2016/09/elasticsearch-logstash.png)



If we look at the above architecture, we can see that we need to learn many different software to build an efficient, reliable and scalable logging system around Elasticsearch. All of these software have a different purpose, different requirements and different configuration.


## Logging to Elasticsearch made simple using syslog-ng

Syslog-ng can fulfill all of these roles. Most of syslog-ng is written in efficient C code, so it can be installed even in containers without extra resource overhead. It uses PatternDB for message parsing, which uses an efficient Radix-tree based algorithm instead of resource-hungry regular expressions. Of course regexp and a number of other parsers are also available, implemented in efficient C or Rust code. The only part of the **pipeline where Java is needed is when the central syslog-ng server sends the log messages to the Elasticsearch server.** In other words, only the Elasticsearch destination driver of syslog-ng uses Java, and it uses the official JAR client libraries from Elasticsearch for maximum compatibility.

![](https://syslog-ng.com/blog/wp-content/uploads/2016/09/elasticsearch-syslog-ng.png)

The goal is to support delivery of log messages to ElasticSearch without depending on Java.For this reason ,in order to break this dependency we have to create A REST ElasticSearch client in C Language which will call the RESTful APIs  

Source : https://syslog-ng.com/blog/logging-to-elasticsearch-made-simple-with-syslog-ng/



## Tasks & Deliverable of the project:

* Implement a REST ElasticSearch client in C (libcurl based)
* Implement the native Elastic destination driver
* Debian packaging of the destination driver

## Benefits
* Faster Execution as we are no longer using Java

### Mentor: Laszlo Budai 


### Co-mentor: Kokan


## Project Schedule

My availability will be about **40 hours** per week to dedicate exclusively to this job. 

### February 12, 2018 - March 27, 2018 (Organizations Announced and Students Apply)
Since the list of accepted organizations was published on the GSoC website, I have started with syslog-ng project from 27th March 2018. 

### April 23, 2018 - May 14, 2018 (Community Bonding)
Estimation of all the required changes

### May 14, 2018 - June 11, 2018 (Coding: stage #1)
* Implementing a REST client in the C programming language
* Tests
* Documentation

### Deliverable #1: June 11 - 15, 2018 (Evaluation #1)

### June 11, 2018 - July 9, 2018 (Coding: stage #2)
* Implementing a syslog-ng destination driver
* Tests
* Documentation

### Deliverable #2: July 9 - 13, 2018 (Evaluation #2)
July 9, 2018 - August 6, 2018 (Coding: stage #3)
* Integration
* Tests
* Documentation

### Deliverable #3: August 6 - 14, 2018 (Final Evaluations)


## Project-related programming skills


| Skills  | Proficiency |
| ------------- | ------------- |
| REST APIS     | Expertise and Certified As Master In RESTful Web Service  |
| C             | Good          |
| Core Java     | Good          |
| Elastic Search| Good          |
| XML,JSON      | Good          |



# Complete Bio

I’m laveen ekka , a 1st year M.tech Student At IIT Kharagpur. Before M.tech ,I was working in Persistent System Limited for  2.6 years from 2014 to 2017.My Joining Designation was Software Engineer and my designation while leaving the company was Senior Software Engineer . Currently at IIT kharagpur,  i’m working on three projects current which are deep learning ,data mining and NLP based.I have used Elastic Search APIs when i was on a search engine project.The project was very short duration but gave a required exposure to the Elastic Search.  


### Name / Email / GitHub / LinkedIn
* Laveen Ekka
* laveen.ekka@gmail.com
* https://github.com/laveen
* https://www.linkedin.com/in/laveen-ekka-7893b79a/


### EDUCATION

**Masters In Technology, IIT Kharagpur (Current)**
Currently Pursuing My M.tech Degree in Computer Engineering 

**Current CGPA = 8.71**

**Bachelors In Computer Engineering**
Completed  B.E from NDMVP College Of Engineering Nashik 

Overall Percentage=65%



**Awards and Achievements**

* Certified As Master In RESTful Web Service 

* You Made A Difference Award For SEP IBM Project

* Stood First in Java Cluster/Assessment (5 Hour Java  Programming Test) at Persistent System Limited

* Client Appreciation on “Optimised A Client ETL from 10 hrs. To 1  hrs”.	 	 	 	



