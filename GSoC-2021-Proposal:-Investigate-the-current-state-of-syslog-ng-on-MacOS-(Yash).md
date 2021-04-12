# **GSOC 2021 Proposal**

## **Basic Information**

* Name: Yash Mathne 
* Email: yash6866@gmail.com
* Time Zone: Arabian Standard Time (GMT+3)
* Education: 2019-Present, IIIT-Delhi, Computer Science and Engineering

## **Project**

MacOS, as of 2021, is not officially supported by syslog-ng. Currently, only the building and the corresponding unit tests are guaranteed on  MacOS (x86 architecture) with some minor changes to the config file. However, what makes syslog-ng a better alternative is the abundance of sources/destinations and the rich filtering capabilities. 

These, unfortunately, don't have any guarantee of working as extensive testing is still pending. Moreover, Apple has also introduced their in-house Apple Silicon laptops with ARM architecture, and no tests have been done on this system whatsoever.

This project aims to test and document the current status of syslog-ng on MacOS and, if possible, provide fixes for the same. This project seeks to extensively test multiple modules with their various plugins on both the macOS architectures. For all the plugins tested, reproducible tests and documentation will be maintained and a root cause analysis provided if a plugin fails to function.
 
## **Motivation**

Having worked extensively on the Linux platform, from writing my shells to compiling my kernel with custom system calls and scheduling algorithms. I have come to realize the importance of log processing when solving system issues and debugging faulty states.

As a macOS power user, I am very excited to facilitate the process of making such a versatile tool available to fellow Mac users. I currently have access to both an x86 Mac and an ARM-based Mac, which would allow me to test on both these platforms simultaneously.

## **Benefits to the community**

Syslog-ng is a famous log management infrastructure for users all over the world. Its rich filtering capabilities, flexible configuration options, and ease of use make it one of the versatile tools on the market. Unfortunately, none of the features that make syslog-ng the swiss army knife of logging applications are guaranteed on macOS.

By the end of this project, we will have documentation outlining the state of most plugins on macOS (both architectures) along with a root cause analysis for when a plugin doesn't work as expected. 

This will benefit us as it will guarantee more features on macOS and provide a roadmap for the issues needed to be fixed to ensure the proper functioning of the plugins that don't work.

## **Requirements**

* Experience with macOS development and debugging

* Familiarity with syslog-ng and the know-how of the various modules

* Thorough knowledge of C/C++

* Familiarity with the various external source/destinations (e.g.: Elasticsearch)
  
* Access to macOS devices (both x86 and ARM)


## **Where I Stand**

Developing/coding on a macOS machine for the past 4+ years has given me quite a bit of experience debugging and troubleshooting on a Mac system.

With the help of the mentors, I have not only been able to successfully build syslog-ng on both x86 and ARM architectures of macOS but also gain a holistic understanding of the application and its various modules. Furthermore, I have tested a few source/destination drivers ( such as network, file, syslog drivers) along with learning how to write configuration files with conditional log paths and basic filtering. All this exploring has provided me with a high-level understanding of how syslog-ng works, and I am no longer overwhelmed by the large codebase.

My previous projects and development history have made me proficient in C/C++ programming and building tools like CMake. I have also had exposure to networking, parsers and various other tools such as SQL, elasticsearch etc, which are used by syslog-ng plugins.

**Areas I need guidance in:**

* Drivers that use technologies I haven't been exposed to before. (e.g.: logmatic driver)

* Structuring formal documentation that aligns with industry standard. 

## **Identifying Testing Needs**

Syslog-ng is composed of various modules, each with its own set of plugins. Plugins are primarily of 4 types:

* Source Drivers
  
* Destination Drivers
  
* Template Functions

* Rewrite Functions
  
* Parsers

Most of the template functions and rewrite functions are simple text manipulation functions without any external dependencies and are theoretically expected to work without a hunch. However, some of them do have external dependencies (e.g.: python template-function) and thus need to be tested. My task would be to identify and test the relevant plugins and provide documentation for the same.

The crux of this project will be to test and document most of the drivers and parsers. Many drivers and parsers, however, are simply reusable configuration snippets that are made using existing drivers and tools. For such plugins, it is sufficient to show that all the tools used in the configuration snippets work on macOS. One such example is the nodeJS driver, which is just a configuration snippet that uses the network driver and the JSON parser. 

In summary, this project will require identifying what needs to be tested and then documenting the test results for the same.

## **Sample Driver Test**

### **Network Source Driver**

The network() source driver can receive syslog messages conforming to RFC3164 from the network using the TCP and UDP networking protocols. It belongs in the afsocket module.

### **Status** 

| Protocol | Architecture | Status |
|:-:|:-:|:-:|
| UDP | x86_64  | Works as expected.|
| UDP | ARM  | Works as expected  |
| TCP | x86_64  | Works as expected.  |
| TCP | ARM  | Works as expected.  |


### **How to Test** 

#### **Configuration File Used**

We can set up our syslog-ng configuration, such that it is listening for TCP and UDP protocol messages on the specified ports. 
```
@version: 3.31
@include "scl.conf"

options {
    stats-freq(10);
};

source s_network_tcp {
    network(port(1999) transport("tcp"));
};

source s_network_udp {
    network(port(5060) transport("udp"));
};

destination console{
	file(/dev/stdout);
};

log {
	source(s_network_udp);
	source(s_network_tcp);
	destination(console);
}
```
#### **Test Functionality and Proof**

When we run syslog-ng with this configuration file, we will begin a server that listens on the respective ports. We can also use netcat, a tool built into macOS, to connect to the recently opened port from the client-side and test it by sending messages.

**Note:** By default, using the network driver will cause syslog-ng to listen on IPv4, which is why we have used the -4 flag with netcat to force IPv4. This can be skipped with TCP as it will try to connect on IPv6, determine this isn’t working, and retry with IPv4. But UDP being connectionless, cannot detect it should fall back to IPv4.

![Test run of network driver on x86_64](https://github.com/yash-mathne/syslog-ng-files/blob/main/Screenshot%202021-04-10%20at%209.05.40%20PM.png)
![Test run of network driver on arm64](https://github.com/yash-mathne/syslog-ng-files/blob/main/Screenshot%202021-04-10%20at%209.07.14%20PM.png)

## **Goals and Deliverables**

The goal of this project is to identify and test all the important modules available on syslog-ng. 

For a given plugin, if it functions as expected, the time required to test is less as opposed to if when a certain driver isn't functioning.
(For example, network source driver performed as expected and took me just a day to understand and complete testing. However, the network destination is erroneous on the arm macOS architecture, and I have spent over 2 days trying to figure out the issue and how to test it).

Given this uncertainty, I have structured the deliverables with a little flexibility in mind. However, the aim is to test all the modules available to us, and if most modules work as expected, the stretch goals seem very achievable.

### **Modules Avaiable**

| Module Name | Module Name | Module Name | Module Name | Module Name |
|:-:|:-:|:-:|:-:|:-:|
| timestamp | confgen | affile | mod-python | java |
| kvformat | afuser | csvparser | afsocket | kafka |
| appmodel | xml | basicfuncs | cryptofuncs | native |
| afprog | disk-buffer | syslogformat | azure-auth-header | openBSD |
| examples | tfgetent | hook-commands | afamqp | pacctformat |
| cef | linux-kmsg-format | graphite | afmongodb | redis |
| map-value-pairs | dbparser | tags-parser | afsmtp | riemann |
| afsnmp | json-plugin | afstomp | afsql | systemd-journal |
| stardate | add-contextual-data | http | afstreams | native |
| system-source | pseudofile | secure-logging | geoip2 | diskq |

### **Defining Priority**

I am currently in the process of figuring out which modules are important to test. Some conclusions I have come to are:

* **Priority 1:**  Modules such as afsocket, affile etc, which are integral to the basic expected use cases of syslog-ng, need to be tested with utmost priority.
  
  * Modules identified till now
  
    * afsocket
    * affile
    * afprog
    * system-source
    * and more.

* **Priority 2:** Modules such as afmongodb, afsql, kafka need to be tested with a high priority as they have external dependencies and can take time to setup and test.

  * Modules identified till now
  
    * afmongodb
    * afsql
    * kafka
    * geoip2
    * redis
    * riemann
    * java
    * python
    * afstomp
    * afsmtp
    * and more.

* **Priority 3:** Modules with no external dependencies, such as the examples module, can be tested once the above two categories are exhausted.

* **Priority 4:** Modules with no drivers and basic parsers, such as json-plugin can be tested with the least priority.

### **Definition of Done**

Identifying and testing all the modules which fall under priority 1 and 2.

### **Stretch Goal 1 (Expected to achieve)**

Identifying and testing all the modules which fall under priority 3.

### **Stretch Goal 2 (Pertaining to available time)**

Identifying and testing all the modules which fall under priority 4


## **Timeline**

**Pre Coding Period**

* Increase familiarity with the mentor and the community
* Keep digging through the documentation and code of the various modules to help identify which modules and drivers to test and which to not. 
* Improve knowledge of the codebase, including project structure, underlying technology, and code style
  
**Note:** I include stretch goal 1 in the timeline as I am expecting to achieve this. However, given that external dependencies could be hard to test or have a root cause analysis for, I have defined it as a stretch goal.

**Week 1 (7 June - 13 June)**

Discuss the findings of reviewing all the modules with the mentors to come up with a definitive list of modules and drivers to be tested under the various priority brackets set up. 

**Week 2 - 3 (14th June - 27th June)**

* Test all the modules defined in priority one.
* Write the documentation for the findings.
* Open detailed issues of any bugs found on Github. 

**Week 4 (28th June - 4th July)**

* Test at least 2 external dependency module from priority 2. 
* Write documentation for the same. 
* Establish a testing methodology for external dependencies. 
* Open detailed issues of any bugs found on Github. 

**Week 5 (5th July - 11th July)**

Phase 1 evaluation and buffer for any unexpected delay:
* Discuss with mentors and analyze the current testing methods, what has been done, are there any shortcomings that can be improved, what enhancements should be implemented in the next phase etc.
* Work on a plan to open issues on GitHub for any bugs that were found during testing. 

**Week 6 - 8 (12th July - 1st August)**

* Finish testing all the priority 2 modules.
* Get documentation reviewed by the mentors. 

**Week 9 - 10 (2nd August - 15th August)**

* Finish testing all the priority 3/4 modules depending on the pertaining time. 
* Prepare documentation for handoff.

## **More Details**

I have no plans for leave during the 10 week coding period and will be able to commit most of my time to this project. I am expected to work at least 18-20 hours a week on this project and more if I fall behind on my timeline. 

Given the uncertain nature of the testing and the time that it can take, I have defined the timeline with priority brackets, however, my work on each test will be thorough. 
