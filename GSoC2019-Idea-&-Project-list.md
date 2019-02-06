Table of contents
=================

1. [Guidelines](#guidelines)

    1. [Hosting, license and other bits of information](#hosting-license-and-other-bits-of-information)
    2. [Adding a new idea](#adding-a-new-idea)
    3. [Submitting a proposal](#submitting-a-proposal)

2. [Ideas](#ideas)

    1. [Analyze and improve JSON performance](#analyze-and-improve-json-performance)
    2. [Improve developer guide by implementing new modules](#improve-developer-guide-by-implementing-new-modules)
    3. [Build and test syslog-ng using a QEMU based environment](#build-and-test-syslog-ng-using-a-qemu-based-environment)
    4. [Improve Debun tool collected information](#improve-debun-tool-collected-information)
    5. [Create syslog-ng configuration snippets for VIM](#create-syslog-ng-configuration-snippets-for-vim)
    6. [Create syslog-ng configuration snippets for VSCode](#create-syslog-ng-configuration-snippets-for-vscode)


[gh:MrAnno]: http://github.com/MrAnno
[gh:jszigetvari]: https://github.com/jszigetvari
[gh:kokan]: https://github.com/kokan
[gh:lbudai]: https://github.com/lbudai
[sng-ose-list]: https://lists.balabit.hu/mailman/listinfo/syslog-ng
[sng-gitter]: https://gitter.im/balabit/syslog-ng

------------------------------------------------------------------------

Guidelines
==========

The ideas herein were contributed by the syslog-ng OSE community, 
by developers, users, and interested students. Some of them may be 
vague or incomplete. If you are a student and would like to apply 
to the Google Summer of Code, ask about any of these ideas either 
on the [mailing list][sng-ose-list], or contact the person proposing it.

Being accepted as a Google Summer of Code (GSoC) student is not an easy task, 
it is competitive. Research the desired topic in depth, and contact the mentor 
and the community. If you have a new idea and would like to add it to the list, 
talk to the community at large, and the developers too, to ensure that there will 
be a mentor for the project, if selected.
 
In case no specific contact is given for a particular idea,
questions can be asked on the [mailing list][sng-ose-list] or on
[Gitter][sng-gitter].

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
happening on the [mailing list][sng-ose-list] or on [Gitter][sng-gitter],
and code hosted on GitHub, where the [main repository][sng:repo] is.
Depending on the proposal, students will be asked to fork 
[syslog-ng][sng:repo].

 [sng:repo]: https://github.com/balabit/syslog-ng

Adding a new idea
-----------------

Before adding a new idea, consult the community and the mentors (see above), 
then follow the template set by other ideas: A title, a brief description, 
expected results, skills required, difficulty, and topics the student may learn. 
See the existing ideas below.

Submitting a proposal
---------------------

To submit your proposal, create a new Wiki page for it, as described [in the GSoC 2019 Proposals][wiki:gsoc2019:proposal] document. Do not forget to also record your proposal on the [Google Summer of Code page](https://summerofcode.withgoogle.com) by posting a link to the previously created Wiki page.

[wiki:gsoc2019:proposal]: https://github.com/balabit/syslog-ng/wiki/GSoC-2019-Proposals

------------------------------------------------------------------------
Ideas
=====

### Analyze and improve JSON performance
**Brief description**

The goal is to improve the performance of JSON parsing/formatting in syslog-ng.
As we are using a 3rd party library(json-c), the task is to compare existing JSON libraries, select the best and replace the currently used library if needed.

Tasks:

 * Performance analysis of JSON parsing and formatting in syslog-ng
 * Compare existing JSON libraries (as syslog-ng is written in C, we need a C lib, or, if the parser is written in C++ but it is easy to port to C, then you can port the library - don't forget to check the license!)
 * Define selection criteria that makes a JSON lib the best.
 * Select the best library and integrate it with syslog-ng.
 * Evaluate the performance of JSON parsing/formatting of syslog-ng with the selected library.

**Proposed by:** [Laszlo Budai][gh:lbudai]

**Mentor:** [Laszlo Budai][gh:lbudai] (co-mentor: [Laszlo Varady][gh:MrAnno])

**Difficulty: medium**

**Deliverables of the project:**
 * There can be sources and destinations (like ElasticSearch) that supports REST API, and mostly these REST APIs using JSON as data format. These modules will benefit from the performance improvements.
 * All the existing JSON-related features will be faster.

**Desirable skills:**
 * Familiarity with syslog-ng
 * Familiarity with C
 * Familiarity with performance analysis

**What the student will learn:**
 * How to use performance analysis tools
 * How to manage a library replacement in an existing project
 * How syslog-ng uses JSON

### Improve developer guide by implementing new modules
**Brief description**

This is a project that has a special goal: make it easier to implement features for GSoC-2020 (and for other open source contributors).

We have a 20 years code base written in the C programming language. Sometimes it is not easy to understand where to start when someone wants to implement a new plugin for syslog-ng. We made several architectural changes during the years and we think, now it is much more easier to implement a destination, or even a source driver for syslog-ng. The task is to implement small, but useful example plugins for syslog-ng and a very detailed, easy to understand guide for developers.

Tasks:

 * Get familiar with syslog-ng plugins (sources, destinations, ...)
 * Design and implement at least 4 plugins (keep it small, stupid)
 * Plugins should be useful for users/testers/developers.
 
**Proposed by:** [Laszlo Budai][gh:lbudai]

**Mentor:** [Laszlo Budai][gh:lbudai] (co-mentor: )

**Difficulty: easy**

**Deliverables of the project:**
 * Small, useful features that can be used for educational purposes as well.
 * Easy to understand developer guide next to code (gitbook).

**Desirable skills:**
 * Familiarity with syslog-ng
 * Familiarity with C
 * Writing skills
 
**What the student will learn:**
 * Architecture of syslog-ng
 * Plugin subsystem
 * How to implement new plugins for syslog-ng
 
### Build and test syslog-ng using a QEMU based environment
**Brief description**

The goal is to build and test syslog-ng for non-x86 platforms.
The platform can be freely chosen by students.

Tasks:

 * Setup QEMU environment
 * Build syslog-ng using the QEMU environment
 * Test syslog-ng using the QEMU environment
 * Test the binary outside of the QEMU environment (on a real machine)
 * Setup an automated build pipeline by using an existing build tool.

**Proposed by:** [Laszlo Budai][gh:lbudai]

**Mentor:** [Laszlo Budai][gh:lbudai] (co-mentor: )

**Difficulty: medium**

**Deliverables of the project:
 * Building and testing syslog-ng on non-x86 platforms could make syslog-ng more stable.
 * Extending the wide range of platforms where syslog-ng is able to operate.

 

**Desirable skills:**
 * Familiarity with syslog-ng
 * Familiarity with C
 * Familiarity with QEMU
 * Familiarity with build tools

**What the student will learn:**
 * How to setup a build pipeline
 * How to build a project in a QEMU environment
 
### Improve Debun tool collected information
**Brief description**

The goal is to improve the current debun tool which make it easy to collect information for further debugging syslog-ng related issues.

Tasks:

 * Collect files referenced in configuration (such as properties file in case of kafka destination)
 * Collect syslog-ng's internal logs with possibly higher log level (debug)
 * Create tests for Debun

**Proposed by:** [Kokan][gh:kokan]

**Mentor:** [Kokan][gh:kokan] (co-mentor: [gh:jszigetvari])

**Difficulty: easy**
 
**Desirable skills:**
 * Familiarity with shell scripting
 * Familiarity with different UNIX systems
 * Familiarity with syslog-ng

**What the student will learn:**
 * Shell scripting in multiple UNIX OS
 * How, and What information is useful to collect

### Create syslog-ng configuration snippets for VIM
**Brief description**

The goal is to make it easier to write syslog-ng configurations in VIM.

Tasks:

 * Get familiar with the syslog-ng config grammar
 * Get familiar with the implementation of the syslog-ng config grammar
 * Create script, which builds a database of the grammar syntax and options
 * Format a snippet database for VIM (existing snippet plugins can be used)

**Proposed by:** [Attila Szakacs](https://github.com/alltilla)

**Mentor:** [Attila Szakacs](https://github.com/alltilla) (co-mentor: )

**Difficulty:** easy

**Deliverables of the project:**
 * With the custom snippets, configs could be written faster and with less syntax errors.
 * The grammar database can be useful for other tasks as well. (check differences between releases, help to write documentation)

**Desirable skills:**
 * Familiarity with syslog-ng
 * Familiarity with any script language
 * Familiarity with VIM

**What the student will learn:**
 * How does BISON work
 * How to build a database from BISON rules
 * How to write custom code snippets in VIM
 
### Create syslog-ng configuration snippets for VSCode
**Brief description**

The goal is to make it easier to write syslog-ng configurations in Visual Studio Code.

Tasks:

 * Get familiar with the syslog-ng config grammar
 * Get familiar with the implementation of the syslog-ng config grammar
 * Create script, which builds a database of the grammar syntax and options
 * Format a snippet database for VSCode (use File > Preferences > User Snippets)

**Proposed by:** [Attila Szakacs](https://github.com/alltilla)

**Mentor:** [Attila Szakacs](https://github.com/alltilla) (co-mentor: )

**Difficulty:** easy

**Deliverables of the project:**
 * With the custom snippets, configs could be written faster and with less syntax errors.
 * The grammar database can be useful for other tasks as well. (check differences between releases, help to write documentation)

**Desirable skills:**
 * Familiarity with syslog-ng
 * Familiarity with any script language
 * Familiarity with VSCode

**What the student will learn:**
 * How does BISON work
 * How to build a database from BISON rules
 * How to write custom code snippets in VSCode
 