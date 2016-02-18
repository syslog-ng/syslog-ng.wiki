Table of contents
=================

1. [Guidelines](#guidelines)

  1. [Hosting, license and other bits of information](#hosting-license-and-other-bits-of-information)
  2. [Adding a new idea](#adding-a-new-idea)
  3. [Submitting a proposal](#submitting-a-proposal)

2. [Ideas](#ideas)
  1. [Monitoring](#monitoring)
     1. [Project: Websocket for syslog-ng](#project-websocket-for-syslog-ng)

  2. [Configuration](#configuration)
     1. [Project: syslog-ng configuration editor web based](#project-syslog-ng-configuration-editor-web-based)

  3. [Language binding](#language-binding)
     1. [Project: syslog-ng for python](#project-syslog-ng-for-python)
     
  4. [Helping troubleshooting](#helping-troubleshooting)
     1. [Project: Log Message flow visualization](#project-log-message-flow-visualization)

  5. [New tool](#new-tool)
     1. [Project: syslog-ng as a command line tool](#project-syslog-ng-as-a-command-line-tool)

  6. [New soure](#new-source)
     1. [Project: Wildcard file source](#project-wildcard-file-source)

[gh:jviktor]: https://github.com/juhaszviktor
[gh:pzolee]: https://github.com/pzoleex
[gh:lmesz]: https://github.com/lmesz
[gh:lbudai]: https://github.com/lbudai
[gh:bazsi]: https://github.com/bazsi
[gh:dnsjts]: https://github.com/dnsjts
[sng-ose-list]: https://lists.balabit.hu/mailman/listinfo/syslog-ng
[sng-irc]: irc://chat.freenode.net/#syslog-ng

------------------------------------------------------------------------

Guidelines
==========

The ideas herein were contributed by the syslog-ng OSE community, 
by developers, users, and interested students. Some of them may be 
vague or incomplete. If you are a student and would like to apply 
to the Google Summer of Code, ask about any of these ideas either 
on the [mailing list][sng-ose-list], or contact the person proposing it.

Being accepted as a Google Summer of Code (GSoC) student isn't an easy task, 
it is competitive. Research the desired topic in depth, and contact the mentor 
and the community. If you have a new idea and would like to add it to the list, 
talk to the community at large, and the developers too, to ensure that there will 
be a mentor for the project, if selected.
 
In case no specific contact is given for a particular idea,
questions can be asked on the [mailing list][sng-ose-list] or on
[IRC][sng-irc].

Hosting, license and other bits of information
----------------------------------------------

As required by the Google Summer of Code program, all contributions
must be available under an open source license. In case of syslog-ng,
we use two licenses: the [GNU General Public License (GPL)][gpl] and
the [GNU Lesser General Public License (LGPL)][lgpl], the outcome of
the GSoC projects will need to use one of these licenses. 
Consult the mentor of the idea for details.

 [gpl]: http://www.gnu.org/licenses/old-licenses/gpl-2.0.html
 [lgpl]: http://www.gnu.org/licenses/old-licenses/lgpl-2.1.html

We also prefer to do development in the open, with communication
happening on the [mailing list][sng-ose-list] or on [IRC][sng-irc],
and code hosted on GitHub, where the [main repository][sng:repo] is.
Depending on the proposal, students will be asked to fork either 
[syslog-ng][sng:repo] itself, or the [syslog-ng Incubator][sng:repo:incubator].

 [sng:repo]: https://github.com/balabit/syslog-ng
 [sng:repo:incubator]: https://github.com/balabit/syslog-ng-incubator

Adding a new idea
-----------------

Before adding a new idea, consult the community and the mentors (see above), 
then follow the template set by other ideas: A title, a brief description, 
expected results, skills required, difficulty, and topics the student may learn. 
See the existing ideas below!

Submitting a proposal
---------------------

To submit a proposal, please create a new Wiki page for it, as described [here][wiki:gsoc2016:proposal], and don't forget to record it on Melange too, with a link back to the created wiki page.

 [wiki:gsoc2016:proposal]: https://github.com/balabit/syslog-ng/wiki/GSoC2016-Proposals

------------------------------------------------------------------------
Ideas
=====

Monitoring
----------
### Project: WebSocket for syslog-ng
**Brief description**

The goal of this project is to create a WebSocket destination, which can push log messages to a web server using the [WebSocket protocol] [websocket:rfc]. The secure connection should be configurable. This destination will be used for alerting by syslog-ng.

**Proposed by**: [Laszlo Meszaros][gh:lmesz]

**Mentor**: [Laszlo Meszaros][gh:lmesz] (co-mentor: [Viktor Juhasz][gh:jviktor])

**Difficulty**: Easy-Medium

**Deliverables of the project**:
 * A sample webserver which is able to receive and handle messages coming from syslog-ng
 * A simple WebSocket destination to communicate with the sample webserver and to
   deliver messages.

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with the WebSocket protocol
 * Familiarity with the C language (deep knowledge not required, but C
   coding experience is strongly recommended)
 * Prior knowledge of the syslog-ng code base is recommended, but not required.

**What the student will learn**:
 * Working with an existing, well-established software project
 * Simple, but efficient multi-threaded programming in C
 * WebSocket protocol knowledge
 * Basic Bison & Flex skills, an introduction into writing parsers and grammars.

[websocket:rfc]: https://tools.ietf.org/html/rfc6455

Configuration
-------------
### Project: syslog-ng configuration editor web based
**Brief description**

syslog-ng has a powerful configuration language. Powerful for administrators and sometimes difficult for users who are not familiar with it, and have not read the documentation in detail.

The goal of this project is to provide a web based application for creating syslog-ng configuration files using drag&drop technique. The application should be written using an arbitrary web framework with javascript. Data model is provided.

**Proposed by**: [Fried Zoltan][gh:deirf]

**Mentor**: [Juhasz Viktor][gh:jviktor] (co-mentor: [Fried Zoltan][gh:deirf])

**Difficulty**: Medium

**Deliverables of the project**:
 * A user-friendly configuration creator web based application.
 
**Desirable skills**:
 * UI design
 * JavaScript
 * web frameworks (e.g.: django)
 * syslog-ng configuration file language

**What the student will learn**:
 * How to create complex but user friendly web application

Language binding
----------------
syslog-ng has a message processing pipe-line built up from: 
 * sources
 * parsers
 * filters
 * rewrite rules
 * template functions
 * destinations

Implementing a destination/rewrite rule/etc. using the C programming language can be 
painful and slow, especially for those who cannot code in C.

The goal of this project is to make it possible to implement elements of the message processing pipeline in other languages than C.

### Project: syslog-ng for Python
**Brief description**

syslog-ng has a message processing pipeline built up from : 
 * sources
 * parsers
 * filters
 * rewrite rules
 * template functions
 * destinations

Implementing a destination/rewrite rule/etc. using the C programming language 
can be painful and slow, especially for those who cannot code in C.

Supporting Python is extremely useful: it is one of the most widespread script languages. The goal of this project is to make it possible to implement elements of the message processing pipeline in Python. Implementing some examples will be required (these examples can be reimplementations of existing features).


**Proposed by**: [Laszlo Budai][gh:lbudai]

**Mentor**: [Laszlo Budai][gh:lbudai] (co-mentor [Juhasz Viktor][gh:jviktor])

**Difficulty**: Medium

**Deliverables of the project**:
 * Python connectors for syslog-ng filters, rewrite rules, parsers, template functions, sources
 * Simple examples on using each connector.

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with the Python language
 * Familiarity with the C language
 * Familiarity with the topic of Python and C integration

**What the student will learn**:
 * How a message processing pipeline is built up.
 * How to export internal interfaces to other programming languages.
 * How to build a multi-language project

Helping troubleshooting
-------------------
### Project: Log Message flow visualization

**Brief description**

* syslog-ng has a message-processing pipeline: sources, filters, destinations, etc... . What we do not have is a tool that shows what happens under the hood.

* When a pipeline-element receives a message, it could log its state in a well-defined format. Those logs could be delivered to a standalone GUI application which then parses them and displays the whole pipeline: shows where the message is, shows queues, ACKs, etc...

* The goal of this project is to create a standalone tool which can help to understand what happens (and when) with a message inside syslog-ng (it can be very useful for educational and/or debugging purposes).


**Proposed by**: [Laszlo Budai][gh:lbudai]

**Mentor**: [Laszlo Budai][gh:lbudai] (co-mentor [Nagy Gergo][gh:ngergo])

**Difficulty**: Medium

**Deliverables of the project**:
 * New syslog-ng feature which can log the state of the message in the processing pipeline.
 * Common message format which can describe the internal state of syslog-ng.
 * An external tool that can visualize the internal state of syslog-ng
   by parsing that common format (online and offline).

**Desirable skills**:
 * Familiarity with how syslog-ng handles the messages 
   (knowing what are the main elements of the processing pipeline is enough)
 * Familiarity with the C language
 * Experience in UI design (preferred GUI toolkit is Qt, but this is 
   not mandatory)

**What the student will learn**:
 * How a log message is delivered to its destination within syslog-ng
 * What are the main elements when processing log messages
 * How to describe and visualize the internal state of an application
 
New tool
-------------------

### Project: syslog-ng as a command line tool
**Brief description**

There are situations when users need a tool which is able to transform log messages read from from stdin, write to stdout: no need to run as a daemon process, no need to collect messages (like several standard UNIX command-line tools).

This is an offline syslog-ng:
 * reads input from stdin (ie. stdin source)
 * writes output to stdout (ie. stdout destination)
 * can read the syslog-ng configuration file from command line

**Proposed by**: [Balazs Scheidler][gh:bazsi]

**Mentor**: [Laszlo Budai][gh:lbudai] (co-mentor: [Balazs Scheidler][gh:bazsi] )

**Difficulty**: Medium

**Deliverables of the project**:
 * Extending syslog-ng functionality to the command line world 

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with the C language
 
**What the student will learn**:
 * How to implement a source in syslog-ng (stdin source)
 * How to create a command line tool from an application designed for being a server app.

New source
-------------------
### Project: Wildcard file source
**Brief description**
* syslog-ng has file source. This source make the syslog-ng to be able to read messages from a file. But if you want to read more than one file, you have to create a source for each file. This is not so comfortable and you probably don't know the whole list of files. The goal of this project is to create new file source which is able to read from many files in a directory (and its sub-directories) matching the given filename pattern (e.g.: directory is: /var/log/ pattern is: *.log)

**Proposed by**: [Juhasz Viktor][gh:jviktor]

**Mentor**: [Juhasz Viktor][gh:jviktor] (co-mentor: [Laszlo Budai][gh:lbudai])

**Difficulty**: Medium

**Deliverables of the project**:
 * New kind of file source logging from many files

**Desirable skills**:
 * Familiarity with syslog-ng on at least a strong user level
 * Familiarity with the C language
 * Familiarity with some of file event handling methods (at least on Linux)

**What the student will learn**:
 * How to implement a source in syslog-ng (file source)
 *  Simple, but efficient multi-threaded programming in C
