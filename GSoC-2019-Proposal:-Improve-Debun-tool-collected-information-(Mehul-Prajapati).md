### About myself
I'm Mehul Prajapati, a graduate student in **Masters of Applied Computer Science** program at Concordia University.

I had participated in GSoC 2018 with a project called syslog-ng: Redis interface.

Apart from college studies, I do competitive programming on HackerRank and online computer science courses (edx, Coursera, Udacity) to improve myself as a software developer. I have 6+ years of professional work experience in C, Linux Bash Shell, and Python programming. Also, I am an active contributor to various open source projects.

I can easily work 20-30 hours per week or even more according to the requirements.

**Location**: Montreal, Canada (GMT - 4)

#### Contact Information
|Name|Link|
|:---|:---|
|Email| mehulprajapati2802@gmail.com|
|Github| https://github.com/mehul-m-prajapati|
|Linkedin| https://www.linkedin.com/in/mehulmp/|
|Twitter| https://twitter.com/Mehul2802|
|Medium| https://medium.com/@Mehul2802|

### Project overview
The syslog-ng-debun tool collects and saves information about your syslog-ng OSE installation, making troubleshooting easier. The goal of this project is to improve the current debun tool by adding new features and developing tests of newly added features.

### Deliverables of the project:
- Collect files referenced in configuration (such as properties file in case of kafka destination)
- Collect syslog-ng's internal logs with possibly higher log level (debug)
- Create tests using [shunit2](https://github.com/kward/shunit2) for Debun

### Why the project is interesting for me?
I like to do scripting tasks which can automate the things. I am fascinated with the design of syslog-ng.
I have used syslog-ng in my project called: Earth quake sensor. Basically, this product can sense the earthquake and then it can send the sensor measurements over Amazon Cloud. On Amazon EC2 cloud instance, I had configured syslog-ng to listen for alarm messages and log those messages in files.

### What are knowledge areas required for the success of the project? 
- Understanding of Debun tool
- Familiarity with shell scripting
- Familiarity with different UNIX systems

### I am comfortable with
- Linux Bash shell scripting: https://github.com/mehul-m-prajapati/bash-scripts
- Python and C programming
- git (Contribution through Pull requests)
- Various Unix flavors: Red Hat, Ubuntu, Solaris, Fedora, AIX, HPUX, Oracle, FreeBSD

### I need to improve on
- Familiarity with the internal working of Debun
- Debun tool coding style

## Project timeline
### 6 May - 26 May: (Community Bonding Period)
- Increase familiarity with the mentor and the community
- Improve my knowledge of Debun script and usage

### 27 May - 10 June:
- Locate files which are referenced in the configuration
(e.g. properties file in case of kafka destination)
- Make a new function in Debun script which can list those files
- Setup a testbench of various Unix systems such as Solaris, FreeBSD, Fedora, Oracle etc.

### 10 June - 22 June:
- Develop tests using shunit2 framework for newly added functionality
- Test the code on different Unix systems (i.e. using testbench or configuring a virtual machine)
- Code review with the mentor

### 22 June - 24 June:
- Submit Phase 1 evaluation

### 24 June - 8 July:
- Phase 1 Review and Changes
- Implement a function which can collect syslog-ng's internal logs with possibly 
higher log level (debug, info, notice, warm, err)

### 8 July - 22 July:
- Develop test cases for newly added code in Debun
- Code review and changes
- Bug fixing

### 22 July - 24 July:
- Submit Phase 2 evaluation

### 24 July - 9 Aug:
- Complete the remaining tasks
- Write documentation

### 9 Aug - 19 Aug:
- Buffer Period
- Review both the code and the documentation

### 19 Aug - 26 Aug:
- Make a new pull request on syslog-ng for all completed tasks of Debun project
- Fix code reviews of pull request
- Submit final evaluation

### Contributions to syslog-ng:
I am actively participating in gitter conversations. Also, I am directly contributing to the syslog-ng's issues. 

### Pull Requests (Feb 2019 - Present)
|No.|Description|Link
|:---|:---|:---|
|1|test_aux_data: rewrite test cases in criterion | [#2583](https://github.com/balabit/syslog-ng/pull/2583)
|2|test_template_on_error: rewrite test cases in criterion | [#2584](https://github.com/balabit/syslog-ng/pull/2584)
|3|format nonliteral fixes | [#2567](https://github.com/balabit/syslog-ng/pull/2567)
|4|test_stats_cluster: rewrite test cases in criterion | [#2586](https://github.com/balabit/syslog-ng/pull/2586)
|5|test_template_compile: rewrite test cases in criterion | [#2591](https://github.com/balabit/syslog-ng/pull/2591)
|6|test_timestamp_serialize: rewrite test cases in criterion | [#2593](https://github.com/balabit/syslog-ng/pull/2593)
|7|test_filters: rewrite test cases in criterion | [#2594](https://github.com/balabit/syslog-ng/pull/2594)
|8|test_cfg_lexer_subst: rewrite test cases in criterion | [#2599](https://github.com/balabit/syslog-ng/pull/2599)
|9|test_decode: rewrite test cases in criterion | [#2615](https://github.com/balabit/syslog-ng/pull/2615)
|10|test_host_resolve: rewrite test cases in criterion | [#2616](https://github.com/balabit/syslog-ng/pull/2616)
|11|test_transport_mapper: rewrite test cases in criterion | [#2617](https://github.com/balabit/syslog-ng/pull/2617)
|12|test_encode: rewrite test cases in criterion | [#2618](https://github.com/balabit/syslog-ng/pull/2618)
|13|test_systemd_journal: rewrite test cases in criterion | [#2619](https://github.com/balabit/syslog-ng/pull/2619)
|14|test_csvparser_perf: rewrite test cases in criterion | [#2620](https://github.com/balabit/syslog-ng/pull/2620)
|15|test_diskq: rewrite test cases in criterion | [#2621](https://github.com/balabit/syslog-ng/pull/2621)
|16|undefined warnings fixes | [#2678](https://github.com/balabit/syslog-ng/pull/2678)
|17|old style definition warning fixes | [#2680](https://github.com/balabit/syslog-ng/pull/2680)