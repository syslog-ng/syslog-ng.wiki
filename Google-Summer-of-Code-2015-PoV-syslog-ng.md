# Google Summer of Code 2015 syslog-ng

syslog-ng is an open source world wide known logging system.

With syslog-ng you can collect logs from any source, process them in near real-time and deliver them to a wide variety of destinations.

syslog-ng allows you to flexibly collect, parse, classify, and correlate logs from across your infrastructure and store or route them to log analysis tools.

This was syslog-ng's second year participating in the Google Summer of Code program. Four of our students did particularly great.


## syslog-ng server monitoring with mobile app: Krishna Kannan

He created a mobile application to monitor the syslog-ng server, there by giving the system administrators an advantage of monitoring the server from any where and anytime in the world. Administrators can track the status of their syslog-ng server using this mobile app and could perform various actions like reload syslog-ng, get statistics, and so on.
This mobile app is available in the google play.
https://play.google.com/store/apps/details?id=com.mobile.syslogng.monitor 

## Java language binding for syslog-ng: Peter Szabo

The syslog-ng had a Java support, but it was only for destinations. Peter's goal was, that extend this Java support and make it possible to write Java plugin for every possible syslog-ng connector (filter, parser, rewrite rule, template-function, and source). Even he faced with a lot of problems, finally the goal was reached. After some fine tunes his work will be part of the syslog-ng.
His work is available at: https://github.com/asdwsda/syslog-ng/tree/f/java-language-binding

## Riak destination for syslog-ng: Parth Oberoj

Riak on the is an open source, distributed database. He implemented the riak destionation.
To do that, he had to use a lot of other open source stuffs, like google protocol buffer, erlang, protobuff-c.
The result is PullRequest ready code, please find the details here: https://github.com/hTrap/syslog-ng/wiki/Riak-Destination

## Graphical configuration tool for syslog-ng: Andras Mamenyak

Andras worked on a standalone graphical tool for creating syslog-ng configuration files.
Sometimes very hard to configure syslog-ng. Lot of drivers with lot of options. If somebody isn't a familiar with syslog-ng configuration, then configuring syslog-ng not an easy task, reading administration guide for the options, etc.
Andras' project was a graphical configurator program which support creating a base configuration. Project is available at:
https://github.com/mamenyaka/syslog-ng-config-qt 
