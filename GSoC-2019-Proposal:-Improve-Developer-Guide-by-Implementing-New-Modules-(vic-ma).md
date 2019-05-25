# Introduction
Documentation plays a crucial role in open source projects. Trying to understand a foreign codebase often feels like being dropped into a maze. The way out is unknown; the flow of the code is not clear; parts and pieces interact with one another in mysterious ways. Documentation is the map that orients new developers and leads them  through this maze of code.

A good developer’s guide—one that is well-written—comprehensive yet easy to understand and economical—makes  software feel less impenetrable and more inviting; it gives a good first impression to potential contributors. And of course, developers are more likely to devote their time and effort into a project if it is easy for them to integrate themselves into it—if they feel guided instead of lost.

Thus, the goal of this project is to improve the GitBook of syslog-ng by adding a chapter for plugin programming, with sections dedicated to the various types of plugins found in syslog-ng. A non-trivial example plugin will accompany each section, to aid in the explanation. This project will attract and aid new contributors to syslog-ng.

# Deliverables
### GitBook Chapter Introduction
A summary of the different types of plugins in syslog-ng: what they are and how they are used.

### `static-file()` and Source Driver GitBook Section
This source driver reads preexisting log messages from a text file. Each time syslog-ng is run, `static-file()` goes to the beginning of the specified file, reads lines/messages inside until it reaches `EOF`, and then it terminates. So, it differs from the standard `file()` driver in that it reads messages already in a text file, rather than wait for new messages to come in.

This will be useful for testing. When designing some other plugin and wishing to test it, rather than manually entering log messages, or even relying on an external script, the messages can simply be placed in a static text file and read each time with `static-file()`.

So why not just implement this as an option or a flag for the existing `file()` driver? To me, their purposes are different enough (this one being for testing, the other for actual use), and their architectural differences I imagine significant enough (since this one purposely avoids remembering file names and positions between runs), that it makes sense for `static-file()` to be its own separate plugin.

This driver will have far fewer options and flags than `file()` to save time, but enough to show how they work.

Implementations of source driver plugins vary drastically. However, they all need to be integrated into syslog-ng. And so, that will be the focus of this section of the GitBook chapter.

### `ordered-parser()` and Parser GitBook Section
This parser separates the elements of messages consisting of an ordered list and places them into corresponding macros. This is best explained by an example:

`"1. Cat 2. Dog 3. Log" → ${List1}=="Cat" && ${List2}=="Dog" && ${List3}=="Log"`

This parser will feature some flexibility in the "delimiter" used:

`"a) Emacs b) Vim c) Ed" → ${ListA}=="Emacs" && ${ListB}=="Vim" && ${ListC}=="Ed"`

This parser differs from the `csv-parser()` in that the delimiters are ordered and therefore non-static.

This section of the GitBook chapter will explain how parsers are implemented and how they work with options and macros.

### `length()` and Filter Function GitBook Section
This filter function filters log messages by their `MSG` character count. It can filter by `length > min` or `length < max` or `min < length < max`, depending on the arguments passed in.

The functionality of `length()` could, of course, always have been achieved by using `match()`. But so could almost any type of filtering, regex being as powerful as it is! Only, power does not mean ease of use, and so this function aims to provide a more user friendly way of filtering messages by length—an alternative to tinkering with regex.

This section of the GitBook chapter will show how to implement a filter function and work with function parameters.

### `IETF-to-BSD()` and Template Function GitBook Section
This template function takes in a `RAWMSG` macro—a whole log message—that complies with the IETF-syslog protocol, and transforms it to comply with the BSD-syslog protocol. Data will likely be lost. A possibility is placing the parts of the IETF message `HEADER` that the BSD standard does not support into the `MSG` part of BSD message.

This will provide backward compatibility for the newer standard. (Although in truth I imagine that if there ever were a need for a function like this, it would have already been made.)

This section of the GitBook chapter will detail how to implement a template function and also highlight some of the differences between the two syslog protocols.

# Skills Needed

### C Programming
 This year, I have been taking a systems programming course which focuses on C and Linux, and I have read K&R prior to that. I would say I have a good understanding of the fundamentals of C (syntax, pointers, memory, etc.); I can read and write non-trivial C programs.

However, I am still a beginner in the language and hope to improve my skills by working with a real-world codebase, through this project.

Last summer, I created a [game](https://github.com/vic-ma/game-of-life-game) based on Conway’s Life, in Python, and a [limit proof generator](https://github.com/vic-ma/machine-epsilon), in Java.

### Plugin Programming
I have read through the syslog-ng OSE Administration Guide and have a solid high-level understanding of how syslog-ng works. I still need to grasp the codebase and learn how to implement the various types of plugins. (If only there were a guide for this!)

### Technical Writing
I can probably write better prose than code, am more fluent in English than Python (although it could be said that these two are the same). This is not to say that I am a bad programmer, only that two of my non-technological pursuits are philosophy and creative writing, and I think myself a better writer than coder—for now, at least.

I have not had much experience with technical writing, however, and am interested in trying it out—especially in the context of an educational guide, which is particularly appealing to me. This project seems like a great way to explore the field; the writing component is a big part of why I chose to apply to this organisation and for this project.

I submitted a pull request to syslog-ng that made some small changes to the README: [#2608](https://github.com/balabit/syslog-ng/pull/2608)

# Timeline

I will work 40 hours a week.

### **Community Bonding Period** (May 6–27)

Familiarise myself with the codebase; learn how to create the various types of plugins.

### **Weeks 1–4** (May 27–June 23)

Complete `static-file()` and source driver GitBook section.

1. Write skeleton for plugin file
2. Implement plugin functionality
3. Implement plugin functionality
4. Write GitBook section

### **Weeks 5–7** (June 24–July 14)

Complete `ordered-parser()` and parser GitBook section.

1. Write skeleton for plugin file
2. Implement plugin functionality
3. Write GitBook section

### **Weeks 8-9** (July 15–28)

Complete `length()` and filter function GitBook section.

1. Write plugin
2. Write GitBook section

### **Weeks 10-11** (July 29–August 11)

Complete `IETF-to-BSD()` and template function GitBook section.

1. Write plugin
2. Write GitBook section

### **Week 12** (August 12–19)

Complete GitBook chapter introduction; buffer.

# Contact
Gitter: Victor Ma @vic-ma

Github: [github.com/vic-ma](https://github.com/vic-ma)

Email: vic.ma@mail.utoronto.ca

Phone: Provided in final proposal PDF

I will be available from, at latest, 12 p.m. EST (5 p.m. CET) onwards everyday, but can start my days earlier if needed.