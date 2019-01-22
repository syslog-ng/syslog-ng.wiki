Table of contents
=================

1. [Guidelines](#guidelines)

    1. [Hosting, license and other bits of information](#hosting-license-and-other-bits-of-information)
    2. [Adding a new idea](#adding-a-new-idea)
    3. [Submitting a proposal](#submitting-a-proposal)

2. [Ideas](#ideas)

    1. [Crypto parser](#crypto-parser)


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

### Crypto parser
**Brief description**

With syslog-ng it is possible to make different type of manipulation on part of the log message, even apply hash function to hide the original information. But the hash function is a not reversible function.  The goal of this project is to create a plugin that makes it possible to encrypt or decrypt part of the log message.

**Proposed by**: [Kokan][gh:kokan]

**Mentor**: [Kokan][gh:kokan] (co-mentor: [Budai Laszlo][gh:lbudai])

**Difficulty**: Easy-Medium

**Deliverables of the project**:
 * A new module that gives the above functionality

**Desirable skills**:
 * Familiarity with cryptography (but not required)
 * Familiarity with the C language (deep knowledge not required, but C
   coding experience is strongly recommended)

**What the student will learn**:
 * Cryptography in practice
 * How to write a module in syslog-ng
 * Basic Bison & Flex skills, an introduction into writing parsers and grammars.


### ODBC destination driver
**Brief description**

The goal is to connect to database servers that are directly not supported by syslog-ng. Not only the traditional SQL databases have ODBC drivers, some of the BigData players also have.

Part of the task is to provide a detailed performance measurement.

Tasks:

 * implement ODBC destination driver
 * performance measurement (ODBC vs. libdbi)
 * Debian packaging of the new driver

**Proposed by:** [Laszlo Budai][gh:lbudai]

**Mentor:** [Laszlo Budai][gh:lbudai] ( co-mentor: [Furiel][gh:furiel], [Kokan][gh:kokan] )

**Difficulty: Easy-Medium**

**Deliverables of the project:**
 * Support a wider range of databases
 * Eliminate libdbi-dependency

**Desirable skills:**
 * Familiarity with syslog-ng
 * Familiarity with C
 * Basic familiarity with ODBC

**What the student will learn:**
 * how to implement a syslog-ng destination driver
 * how to use SQL destinations in syslog-ng
 * ODBC, unixodbc

