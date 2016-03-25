# Syslog-ng configuration editor web based using ASP.NET MVC

## Abstract
Syslog-ng is a powerful open source tool that can manage large amount of log files. While creating it's configuration file, it demands huge level of understanding of its format and syntax which is easy for an administrator while needing much skill from a normal user.


In the heart of syslog-ng lies its config file that controls the flow of messages from listed source and destinations. This project will make creating config file of syslog-ng an easy and well guided task.

## Goal of the Project
Developing a user friendly GUI web app for creating syslog-ng configuration files using simple drag and drop technique.

Also the user must be able to conform to the best practices followed by existing syslog-ng community so that application behaves as expected.

The final goal is to create a config file based on user's selected elements and their properties.


## How I wish to approach this
- Main idea is to make process of making config files simpler.
- Develop a web app in MVC framework using ASP.NET with coding in C#.
- The development part will be done in Visual Studio 2015 IDE using .NET Framework 4.6.
- The setup is controlled by a yaml file. Yaml library is very well supported in C# and has close integration with .NET framework 3.5 and above. (See parser for yaml in C# here <http://www.codeproject.com/Articles/28720/YAML-Parser-in-C>)
- An example of ASP.NET drag and drop in ASP.NET is [here](http://demos.telerik.com/aspnet-ajax/listview/examples/itemdragdrop/defaultcs.aspx).
- Data model will be given hence it will fit in easily into MVC framework.
- Front End will contain various options such as Add source, Add destinations, Add filters, global objects, etc.
- I will use Bootstrap and wireframe ( or any other better website suggested )for front end design.
- User will have the ability to drag and drop and place various objects in place to create a network like structure that shows the complete functioning of the .conf file.


- I will follow a color code for each object so it is easy for user to visualize each element.
- Final result will be a down-loadable syslog-ng.conf file. 

## Timeline

### March and April:
- Set up syslog-ng dev enviroment (already done).
- Read and study the documentation of the basic concepts of syslog-ng.conf configuration file.
- Discuss early strategies with Mr. Juhasz Viktor and recieve feedback from syslog-ng developer team.
- Make sure I have understood each and every functionality needed.

### May:
- Implement each feature to be included seperately after review from mentor.
- Incorporate each feature in basic UI design and submitting to Mr. Juhasz Viktor for review.
- Using bootstrap, css and javascript for creating user friendly experience.
- Create parser for yaml file in C#.
- I will be unavaliable from 10 May to 20 May due to my college's final exams.

### June:
- Start making documentation and user guide.
- Develop the configuration editor panel and implement drag and drop feature.
- Make sure web app architecture is in agreement with given data model.
- Create unit tests for each module.

### July:
- Testing of initial releases and work on any bugs with help the support of my mentor and syslog-ng dev team.
- Get user reviews and expand functionalities.
- Final touches to UI to make it easy to use.
- Optimisation of Web app as a whole.

### August:
- Finalize documents and user guides.
- Organize the code and remove any bugs.
- Get reviews from my mentor.
- Test the final release.

## Future Goals
If time permits, I am also thinking of providing an option for the user to upload his current syslog-ng.conf file to start his editing starting from his current file and not from scratch. This will save extra effort on behalf of the user.

Also the web app will provide certain templates for quick creation of some basic config files that are needed from time to time.

## About Me
Hello,   
My name is Rajat Saxena, a sophomore undergraduate studying in Indian Institute of Information Technology, Allahabad, India. I am a Programmer and a Web Developer with several projects experience using technologies like ASP.NET, Css, Javascript, Node.js, etc.   
   
I would like to work on the project "syslog-ng configuration editor web app using ASP.NET" under GSOC 16 as I consider myself to be a creative UI designer and an efficient programmer. I have 4 years of experience in C/C++, C# and Java. I have completed a 6 week training course on ASP.NET certified by HP. I have completed courses in Principles of programming languages, Theory of Computation, Design and analysis of Algorithms and Operating Systems that will prove to be useful during development of this web app. 
     
Please take a look on my Personal Website and github profile to learn more about me and my projects. I would love to work with syslog-ng as an open source community and gain more knowledge.

## Contact Me

- Name: Rajat Saxena
- Email: rajat8171@gmail.com / iec2014072@iiita.ac.in
- Phone: +91 8171 359 599
- My Website: www.rajatsaxena.in
- Github: www.github.com/srajat