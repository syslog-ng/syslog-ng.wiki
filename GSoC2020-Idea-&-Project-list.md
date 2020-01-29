Table of contents
=================

1. [Guidelines](#guidelines)

    1. [Hosting, license and other bits of information](#hosting-license-and-other-bits-of-information)
    2. [Adding a new idea](#adding-a-new-idea)
    3. [Submitting a proposal](#submitting-a-proposal)

2. [Ideas](#ideas)

    1. support for RFC6587-style protocol auto-detection (e.g. whether we need to use byte-counting or not, based on the first initial bytes of a syslog connection)
    2. add support for templates in the topic() option of the kafka() destination
    3. add support for reingesting orphaned disk queue files (that can be initiated on demand via syslog-ng-ctl and that survives a syslog-ng restart and which handles syslog-ng flow control gracefully)
    4. use the "arrow" syntax for specifying options in the Python/Java destinations (similar to kafka())
    5. add support for Elastic's beats protocol so that syslog-ng can natively interface with any Elastic agent
    6. csv-parser() enhancements: $(list-*) template function compatible output, allow the omitting of the columns() argument, in which case it uses $1, $2, $3 as values
    7. add support for converting arrays into $(list-*) compatible values in json-parser() (currently it uses an arcane mechanism where an index is appended to the name-value pair's name)
    8. add $(dns-resolve-name) template function
    9. add regexp-parser() that uses a PCRE expression to extract name-value pairs from an input. Should support multiple regexps and a prefix() option
    10. add ipv4 CIDR based matching to add-contextual-data(), once completed add ipv6 too.
    11. create MQTT source and/or destination
    12. investigate the current state of syslog-ng on MacOS (build capability, feature coverage)
    13. migrate travis to github actions, create tests for currently untested sources/destinations, which are now supported with github actions docker services (redis, ...)
    14. gather syslog-ng dependencies and create a place, where we are notified about new releases of them


[gh:alltilla]: https://github.com/alltilla
[gh:MrAnno]: http://github.com/MrAnno
[gh:jszigetvari]: https://github.com/jszigetvari
[gh:kokan]: https://github.com/kokan
[gh:lbudai]: https://github.com/lbudai
[gh:bazsi]: https://github.com/bazsi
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

 [sng:repo]: https://github.com/syslog-ng/syslog-ng

Adding a new idea
-----------------

Before adding a new idea, consult the community and the mentors (see above), 
then follow the template set by other ideas: A title, a brief description, 
expected results, skills required, difficulty, and topics the student may learn. 
See the existing ideas below.

Submitting a proposal
---------------------

To submit your proposal, create a new Wiki page for it, as described [in the GSoC 2020 Proposals][wiki:gsoc2020:proposal] document. Do not forget to also record your proposal on the [Google Summer of Code page](https://summerofcode.withgoogle.com) by posting a link to the previously created Wiki page.

[wiki:gsoc2020:proposal]: https://github.com/syslog-ng/syslog-ng/wiki/GSoC-2020-Proposals

------------------------------------------------------------------------
Ideas
=====
