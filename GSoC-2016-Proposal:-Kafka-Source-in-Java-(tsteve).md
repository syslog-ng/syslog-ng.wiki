#GSoC 2016 - Kafka Source in Java 

##1. Brief Description of the project 
Syslog-ng is an open-source management solution. One of it’s important characteristic is its near real timeliness. To increase on it’s speed horizontal scaling will be a very good option. Reading messages from apache kafka will go a long way to achieve this. 

##2.1. Why this Project will be useful to syslog-ng and/or the community 
Speed: Apache Kafka is a very fast messaging system. It can handle hundreds of megabytes of reads and writes per second from a great variety of clients. Enabling syslog-ng to consume messages from kafka will boost the speed of log transfers in the relay mode. 

Scalability: Consuming messages from kafka will introduce the implementation of horizontal scaling in syslog-ng. Kafka will make it possible to increase then number of machines in a cluster transparently without downtime. This will be of great help when the number of log messages increase and scaling becomes primordial. 

Durability and Persistence. In the relay mode, even if the connections breaks , the logs ( data ) will still be available because there are replicated and persisted on disk. 

##Why the project is interesting to me. 
I am a computer enthusiast, and I always like to keep in touch with lattest technologies. Kafka being one of the most recent and widely used technologies, increases my zeal to work with it. Also , I have used many open-source technologies like Linux, android, and I think succeeding in gsoc will be a great steeping stone for me to enter the open-source world. After successful completion of the project, I also intend to make the project my end of training project in my school. 

###3 Goal of the project. 
The project aims at making Syslog-ng consume messages from Kafka. 

###4 Knowledge areas required for the success of the project 

          *Java - familiar
          *Kafka concepts  - familiar
              *Producers   - familiar
              *consumers   - familiar 
         *Syslog-ng concepts   - a little bit familiar , still to be improved 
         *Syslog-ng implementations  - Still to be improved 
 


##5.0 Schedule of work 
On a general basis, this is how I intend to go through the project 
Increase familiarity with syslog-ng code base and implementation 
Defining consumer (Syslog-ng) configurations for Kafka
Implementation of the consumer 
Testing 
Improvements 
Documentation
Putting all of this into a time line. We have 

###Before April 22, 2016
Improve knowledge and usage of Syslog-ng as a user. 


### April 22, 2016 - May 22, 2016       Community Bonding 
Increase familiarity with syslog-ng 
Clarify any doubt on proposal timeline and related Syslog-ng concepts
Modeling of system ( sample UML diagrams )

###May 23, 2016 - May 30, 2016        Working Period ( week 1 )
Defining and implementing consumer configuration to connect to Kafka 
_deliverable_ : configuration files and code base 

###May 30, 2016 – June 5, 2016        Working Period ( week 2 )
Implementation of consumer
_deliverable_ : code base ( Zookeeper or producer should be able to acknowledge consumer has connected )

###June 6, 2016 – June 20, 2016         Working Period ( week 3, 4 )
Implementation of consumer continues
_deliverable_: code base ( all if not most features of a high level consumer done )

###June 21, 2016 – June 27, 2016        Midterm Evaluation ( week 5 )
Completion of undone features on the consumer
_deliverable_ : complete code of consumer , some unit tests

###June 28, 2016 – July 8, 2016        Working continues ( week 7, 8 ) 
Basic Unit Testing ( second semester examinations are in this period as indicated here )
_deliverable_: basic tests of the application

###July 9, 2016 – July 19, 2016         Working continues ( week 9, 10 ..)
More Unit Testing
_deliverable_: advanced unit tests

### July 20, 2016 – July 31, 2016         Working continues ( week 10.. , 11 )
Improvement of any flaw based on Unit Tests
_deliverable_: corrected consumer code with adjusted unit tests.

###August 1, 2016 – August 9, 2016     Working continues ( week 12 )
Documentation of project
_deliverable_: necessary documentation of the project


###August 10, 2016 – August 15, 2016        Working continues ( week 13 )
Rounding up and Unforeseen
_deliverable_: entire project code and related documentation


###Other Commitments 
I will be writing second semester examinations possibly in between or around the 28 June and 8 July as can be seen on the University School Calendar of Activities 



###About Me. 
I am a final year computer engineering student of the [University of Buea](http://www.ubuea.cm/). I am an active developer and promoter of the [silicon mountain](https://en.wikipedia.org/wiki/Silicon_Mountain). I have been a developer at [Njorku](http://njorku.com/) Cameroon and [Afrovision group](www.afrovisiongroup.com/). In Njorku, I have been one the main developer in the reconstruction of the platform where we used apache Kafka as a messaging system between the crawler and the indexer of the job search engine. Also , I had carried out some simple producer and consumer application in Kafka as can be seen on this repository.  

###Important links 
Kafka repository 
Internship report document


###Contact Information 
Name : Tcheutchoua S. Steve L.  
Number : (+237 ) 671173895   
Email : tcheutchouasteve@gmail.com  
[Twitter](https://twitter.com/Tcsalist)   
[LinkedIn](https://www.linkedin.com/in/tcheutchoua-steve-1bb0a2a0)

