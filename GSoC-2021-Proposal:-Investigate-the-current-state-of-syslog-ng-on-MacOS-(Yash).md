# **GSOC 2021 Proposal**

## **Project: Investigate the current state of syslog-ng on MacOS**

MacOS, as of 2021, is not officially supported by syslog-ng. Currently, only the building and the corresponding unit tests are guaranteed on  MacOS (x86 architecture) with some minor changes to the config file. However, what makes syslog-ng a better alternative is the abundance of sources/destinations and the rich filtering capabilities with its parsers. These, unfortunately, don't have any guarantee of working as extensive testing is still pending. Moreover, Apple has also introduced their in-house Apple Silicon laptops with ARM architecture, and no tests have been done on this system whatsoever.

 This project aims to test and find out the current status of syslog-ng on MacOS. The goal of this project is to extensively test all the drivers on both the MacOS architectures and provide a root cause analysis for if a given driver is not working. This project will help port syslog-ng to MacOS by providing a list of what needs to be fixed for the same. The student will also be expected to produce formal documentation outline the same for each driver. 

## **Motivation**

Having worked extensively on the Linux platform, from writing my own shells to compiling my kernel with custom system calls and scheduling algorithms. I have come to realise the importance of log processing when solving system issues and debugging faulty states.

Syslog-ng is a famous log management infrastructure for users all over the world. Its rich filtering capabilities, flexible configuration options, and ease of use make it one of the versatile tools on the market. Unfortunately, all these advantages are not yet available to anyone working on MacOS as syslog-ng is not yet officially supported.

As a MacOS power user, I am very excited to facilitate the process of making such a versatile tool available to fellow Mac users. I currently have access to both an x86 Mac and an ARM-based Mac, which would allow me to test on both these platforms simultaneously.

## **Benefits to the community**

By the end of this project, I intend to have proper documentation for the state of every driver in syslog-ng on MacOS. This is will include the status, any changes required to make it work and a root cause analysis if it doesn't work, for both the x86 and ARM architectures. 

If the solution for the issue falls in my scope of understanding I will also attempt to fix it as a stretch goal. However, at the very least corresponding issues will be opened on Github.

The benifits to the community will be two fold: 

- Proper documentation for how to get a driver to work on MacOS and information if it doesn't. 
- A roadmap with the issues required to fix to successfully port syslog-ng to MacOS. 

## **Requirements**

- Familiarity with MacOS development and debugging

- Familiarity with syslog-ng and the know-how of the various drivers

- Familiarity with the languages like C, C++, Python
  
- Ability to write formal documentation

- Access to a MacOS device (both x86 and ARM)


## **Where I Stand**

I have been developing/coding on a Mac system for the past 4 years now. Given that a lot of my projects required me to use tools such as syslog-ng which weren't offcially supported on MacOS, I have quite a bit of experience debugging and troubleshooting on a Mac system. 

With the help of the mentors I have successfully built syslog-ng using the source files on both x86 and ARM version after making a few changes.Subsequently, I have also played around with the configuration files to personalise my logs and test drivers such as TCP. While the testing wasn't hard, understanding what the drivers do and how they work took a deep dive into the documentation and code base. As a result however, I now have a high level understanding of how syslog-ng works and am no longer overwhelmed by the large codebase.

 My coursework and previous internships have made me proficient in languages like C, C++, Python which are primarily used for this project. For these projects I have also had to write documentation outlining the functioning of my given product/module.

Areas I need to improve and seek guidance in are :

  - Understanding the functioning of certain drivers and testing them. 
  (While testing the TCP driver for instance, I seeked the help the mentors to figure out how to test sending messages)

  - Writing formal documentation for the findings. (While I have had to write documentation for my projects in the past, it has never been for such a big open source project, so I would have to seek help on how to structure my documentation)

## **Goals**

The goals of this project are as follows: 

- Test almost every driver mentioned below. 
- If working, report the findings in the documentation. 
- If not, do a root cause analysis for the same and pin point the issue. 
- If the issue is solvable, provide fixes for the same.
- If not, open a issue regarding the same. 
- Document all the fixes/issues.

| Driver 	| Type 	| Driver 	| Type 	|
|:-:	|:-:	|:-:	|:-:	|
| example-diskq-source 	| Source 	| example-destination 	| Destination 	|
| example-msg-generator 	| Source 	| http 	| Destination 	|
| example-random-generator 	| Source 	| java 	| Destination 	|
| fifo 	| Source/Destination 	| kafka-c 	| Destination 	|
| file 	| Source/Destination 	| mongodb 	| Destination 	|
| network 	| Source/Destination 	| pseudofile 	| Destination 	|
| openbsd 	| Source 	| redis 	| Destination 	|
| pipe 	| Source/Destination 	| riemann 	| Destination 	|
| program 	| Source/Destination 	| smtp 	| Destination 	|
| python 	| Source/Destination 	| snmp 	| Destination 	|
| python-fetcher 	| Source 	| sql 	| Destination 	|
| stdin 	| Source 	| tags-parser 	| Parser 	|
| sun-stream 	| Not Relevant 	| add-contextual-data 	| Parser 	|
| sun-streams 	| Not Relevant 	| csv-parser 	| Parser 	|
| syslog 	| Source/Destination 	| date-parser 	| Parser 	|
| systemd-journal 	| Source 	| db-parser 	| Parser 	|
| systemd-syslog 	| Source 	| geoip2 	| Parser 	|
| tcp 	| Source/Destination 	| grouping-by 	| Parser 	|
| tcp6 	| Source/Destination 	| json-parser 	| Parser 	|
| udp 	| Source/Destination 	| kv-parser 	| Parser 	|
| udp6 	| Source/Destination 	| linux-audit-parser 	| Parser 	|
| unix-dgram 	| Source/Destination 	| map-value-pairs 	| Parser 	|
| unix-stream 	| Source/Destination 	| python 	| Parser 	|
| wildcard-file 	| Source 	| snmptrapd-parser 	| Parser 	|
| amqp 	| Destination 	| syslog-parser 	| Parser 	|
| stomp 	| Destination 	| xml 	| Parser 	|

## **Project is done when**

Given there are over 50 drivers that need to be tested on 2 architectures, it could be possible that at the end of this term all of them have not been covered. 

Which is why I am defining the project to be done when all the source/destination drivers are tested and have documentation written for.

**Strech Goal** : Test and document all the parsers.

While this is how I have defined the done goals and the stretch goals, given the similarities between many of the drivers, I beleieve it can be expected that the strech goals will be met. 

## **Timeline** 

Will be added after a review. 