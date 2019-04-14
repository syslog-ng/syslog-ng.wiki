# Analyze and improve JSON performance.

## Abstract
syslog-ng is the open-source implementation of the _syslog_ protocol. It is a log management system with content based filtering, rich filtering capabilities and flexible configuration. It can transfer logs to
a central log server in an encrypted channel. It has real-time message classification with the ability to filter, parse and rewrite the logs. With multi-threaded processing,it can process over 650,000 messages per second real-time. It supports a large variety of destinations like NoSQL databases, key-value stores along with message queueing.

This project aims at improving the JSON parser/formatter performance in syslog-ng. The goal is to improve the performance of JSON parsing/formatting in syslog-ng. As we are using a 3rd party library(json-c), the task is to compare existing JSON libraries, select the best and replace the currently used library if needed.

## Project Goals 
* To analyse the existing JSON formatter in syslog-ng. This includes finding the shortcomings and the advantages. 
* Discussing with the mentos to prioritize the use-cases and scenarios so as to extract the metrics for evaluation which will judge the JSON library.
* Analyse and study other JSON libraries available online and compare them using the metrics developed in the previous steps.
* Implement the JSON parser with the data obtained by using the components from the JSON parsers available.
* Optimizing the resultant code to work optimally with syslog-ng.
* Integrate with syslog-ng.
* Perform diagnostic and regression tests and get the code production ready.

## Deliverables
* A detailed analysis of the JSON parser scenario in the open-source world. An effective document which includes all the required information to go forward with improving the parser.
* An improved JSON parser with the bells and whistles to optimize the performance for syslog-ng with complete documentation.

## Knowledge Area

* I have extensive experience in coding in C/C++. I have worked on many projects that deal with libraries, parsers and big-datasets. I have built a mini-compiler with lexer, parser. I have written 50,000+ lines of code in C/C++.
* I have completed GSoC 2017 in my sophomore year as a computer science udergrad under the "FreeType organisation. The complete code is written in ANSI C.
* I have experience with various DBMS. My projects include setting up NoSQL database which serves for 5000+ users. I have also written programs with SQL database support.
* I have experience in image processing and machine learning giving me knowledge and skills to deal with big-data sources. 
* I have written multiple Bash scripts taking advantage of the linux libraries. Extensive use of Bash can be used in my GSoC 2017 project.

## Project Timeline
### Phase 1 (Week 1-4)
* Get familiar with the code and the library.
* Discuss with the mentor about the shortcomings of the current version.
* Research and Analyse other JSON libraries
### Phase 2 (Week 5-8)
* devise metrics for evaluation.
* compare libraries and the parsers.
* Implement the required changes/modules
### Phase 3 (Week 9-12)
* Optimization
* Integration into syslog-ng
* Documentation
* Testing

## Personal Information
|**Name**|**Details**|
|:---------------|:---------------------|
|Name|Kushal K S V S|
|Country|India|
|Email|kkushal32@gmail.com|
|University|IIT Guwahati|
|Time Zone|Guwahati, India UTC+5:30 |
|Github|https://github.com/ksvskushal|
|LinkedIn|https://www.linkedin.com/in/kushalksvs/|