# Context

Syslog-ng is an enhanced and highly configurable logging daemon which supports a wide range of input and output methods and data formats. It has the ability to monitor sources for messages which it proceeds to process, filter and classify as the users requires, before routing them to a final destination, either locally or on another server entirely.

Syslog-ng interfaces with the user entirely through its configuration file. Here users may, define multiple sources from which they are interested in collecting log messages, define filters and rewrite rules they wish to run the log messages through, define destinations they wish to route the messages to, and tie these all together into log paths, which specify an origin, path,processing and destination for log messages. It also allows the user to invoke a vast array of options that modify the software's behavior.

# Summary

Syslog-ng's configuration language would appear to be created by programmers for programmers, as its syntax closely mirrors that of the C programming language, complete with curly brace block scopes and semi colon delimited statements. This may cause writing the configuration file to be an unfamiliar and uncomfortable endeavor for users inexperienced with programming, and possible even for those who are programmers,but wish to seek respite from having to write C whenever possible.

Additional complexity is introduced in the form of vast array or options, drivers, parsers and other objects and functions at the users disposal. Each of these may then accept further functions and options. These functions provide invaluable facilities to the user which they would surely desire to integrate into their configuration, given that they are willing spend the time to research and utilize these features, all of which are present in it's 360+ page administrator guide. 

As such, this proposal outlines plans to create not only a drag and drop interface for creating configs that abide by the syntactical rules of the configuration scheme, but one which also provides appropriate prompts and tool-tips to ensure users don't miss out on nor misuse the useful features of the software, tucked away in the corners of the admin guide.

# Benefits

This project will allow users to quickly setup new and complex configurations for syslog-ng. It will provide them with a way to visualize the paths and processing through which their messages flow, in a similar vein to network diagrams. This new interface thus, lowers the barrier to entry for new users to the system and may contribute to an increased in it's number of users. 
The visualizations this project will enable would also create a new medium through which system administrators can refer to and share the different possible structures of their syslog-ng configurations.

# Goals
The success of this project entails determining and putting in place the facilities and functionality to provide the end user benefits stated above. These facilities and functionality are listed below.

* A database of all the objects and functions that can be utilized in the syslog-ng config file, and their relationships to each other.

* A font-end web interface for making additions and modifications to this database.

* A front-end ,drag and drop based, web interface for creating, editing, grouping and relating configuration objects graphically.

* A set of front end facilities to convert these visualizations into actual configuration snippets and vice versa.

* A set of front-end ui functionalities to support user discovery and appropriate usage of the objects and functions available to them, through intelligent tool tips, prompts and meta data based searching.

# Required knowledge and skills
Completing this project will require a strong grasp of or skill with the following technologies and concepts.

* Database Design
* Back-end web development
* Ui design
* front-end web development
* the syslog-ng configuration language
* Bison and Flex, grammars and parsing

# Implementation

The following outlines the structure of my intended solution to the problem at hand.
The project will consist of the following.

## Database Models
A database of all the objects, functions, and their relationships that can be used in the config file.

In order to enable smart, context aware assistance to users on the front-end, we need to keep models of each object and function, their associated meta data (name,description etc), and relationships to other objects (required params, optional params, options etc). 

The different kinds of objects present in syslog-ng configuration specification are:
* Source drivers
* Destination drivers
* Global Options
* Macros
* Parsers
* Functions/parameters

and then there are object types which users can define by utilizing the above objects:
* sources
* destinations
* Filters
* Rewrite rules

## Rest Api 
A rest Api to interface with the database allowing to to be easily extended.

I intend to implement this rest api using the ruby on rails framework.

## Front-end factories for instantiating models
Front end factories for each object type will be written to consume the information in the database through the rest api and use this information to generate constructor functions which accept parameters and instantiate valid representations of the data models.

## A front end canvas with a drag and drop interface for visualizing configurations.

A drag and drop interface on which the sources, destinations and log paths can be visualized, created and manipulated. ** Library to use, detail disc of use cases**

On this canvas,the objects that make up log paths will be visualized in a manner similar to network diagrams or class diagrams.

## 

# About me
* Name: Radcliffe Robinson
* Github: github.com/Steams
* Email: radclifferobs@gmail.com

For me, this project represents an opportunity to further my progress towards the mastery of programming for the web environment and to exercise a level of my aesthetic competence and creative freedom which i have not had the opportunity to in a professional context. '

I have, for the past few years, been passionate about web development because i feel that, as an api for building user interfaces, it provides a level of structural freedom which allows us as developers to restructure or code base to best represent each unique solution as well as an unparalleled ease of implementing complex features.
This has made the web my favorite programming interface, one which has consistently been able to scale with the programming ingenuity of its developers and to the demands of its users.

I have, for the past few years, been passionate about web development as a user interface with the ability to support to a variety of functionality and to scale with the programming ingenuity of its developers and to demands of its users. 
I view front-end development as a simple choice of api and the freedom of design, the ease with which
complex features can be implemented, and the ability to freely change the structure of the codebase to best represent the solution




