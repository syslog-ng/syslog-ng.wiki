# The main purpose of this project has the following points:
1.　 The aim of the project is a websocket destination it can be used to send collected logs to services that listens via websocket, adding a branch function websocket to Syslog-ng.

2.　 Create a web page, the main purpose of this page is to receive websocket sent from the syslog-ng log data, then the data to the user. It is convenient for users to remotely view data.
# Motivation Project
　　
Although the current syslog-ng can also customize their own user to collect information, but the data are required for each file stored locally or sent to the network, but in a local file to view the data can not be updated in real time up to user, the user needs to update the contents of a file each time you refresh. Sent to the network port can also require the user to write client receives log data, this is very troublesome.

　　If a websocket is created so that not only can log data for real-time updates to the user, but also can send log information to any a listening service and the client (page). If users want tp monitor the data, then they can remotely open a browser page to see the syslog-ng information, so you can combine the characteristics of the web server to dynamically present real-time information to the user. 

　　And the main thing is that it can be achieved alarm. Once the data that user is monitoring  throws the problems, it can make use of the client (page) to alert the user in real time.
Through this project I can learn a lot, I can become more familiar with the development of the C language, as I have done some websocket small programs, through this project I can learn more about websocket, more thorough development of websocket is understandable. And this chance I can make some contribution on an open source project.their own open source project I appreciate this idea, also worked on a number of contributions to open source projects, such as DroidBox, so we can all learn from each other and help each other learn faster and better

# knowledge required

The project mainly requires a knowledge of the following:

(1)Familiar with the C language development, have a deep understanding of C language

(2)Familiar Websocket protocol, should be familiar with the use of libwebsocket, understand its various api calls,it is better to know source code of it.

(3)Familiar with syslog-ng, need to understand its working mechanisms and operating principles,  also familiar with its source code.

(4)I have experience in developing web server, because of the need of the project to make a page to accept log data.

　　So far I am very familiar with C and C ++, I had the experience in C++ programming, also I use some other languages. For websocket before I wrote some of the demos, and understood the difference from the Http protocol.

　　Syslog-ng before during the project just used, also understand the operational mechanism, but did not have the study of the source code yet. Experience in web server development had many reasons, including php, spring like. I have no obstruct in webserver development.

 　I still need to learn more about libwebsocket, the best thing familiar to every api and source code, So that subsequent development will be more successful. There has been no previous studies Syslog-ng source code before, this is what I need to spend time to study, but before I had the experience in reading the source code analysis, it is believed that as long as I work hard to do well should not be a problem.

# Time schedule!

## Before official start

　　Before the project official started, I'll  focusing on learning syslog-ng source code, understand it thoroughly. Also there is a focus on learning libwebsocket this library, because it will be used in the subsequent development, mainly to learn its api, etc., and then use it to write some demos. During this time, if you have any tasks to me, I will be very happy, because it will be helpful for me to from your tasks.

**Week 1-3**：

Development the websocket, to enable it to collect log data and to transmit data.

**Week 4-5**：

Design the display of web server page, it can effectively display data, but also to give the user a good user experience. Design data format that is to be sent to the page, and then the test.

**Week 6**：

Design data alarm function, once the monitoring error log information, page can  notify user immediately

**Week 7-8**：

Integration project, allowing the project to achieve the desired results.

# About me

　　I am jiawei Qin, a graduate student in Beijing university of posts and telecommunications, China, majoring in computer science and technology, with the main research direction of network security.I am familiar with the Linux operating system, and now all of the work environment is in the Linux environment. I've used eclipse to make some small  android applications. I have participated in the competition of ACM ,which is written in C and C + + . I have both written a small example of websocket and used the syslog - ng .

Project experience: 

(1).Android dynamic analysis: dynamic tests to analyze the application of the sensitive behavior (network to send data, telephone, send messages, etc.)

(2).Connect6 using C++: the man-machine game , which is similar to backgammon , but the rules showed that the winner should get an unbroken row of six stones. The main algorithm is to use the game tree algorithm and the pruning operation as well as the depth search algorithm.

(3).With SSH framework in JavaWeb done a web version of the chess game with platform, users can use the browser login, the user can choose to create a game or join a game room, between the two users can real-time dialogue.

**Name** : jiawei　Qin

**University** : Beijing university of posts and telecommunications

**Email**: qjwliberator@gmail.com

**GitHub**:  [https://github.com/liberatorqjw](https://github.com/liberatorqjw)

**Phone number**: +86　13051579185