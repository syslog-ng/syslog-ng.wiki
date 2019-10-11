# How to use Kira
Last updated: 2018.09.05 by mitzkia

## General information
URL: https://ci.syslog-ng.com

Or there is direct link in the pull request in the commit status (for example: Kira — Build started, click on details)

**Login:**
Use your github account

**Permissions:**
* Any autheticated github user can see the build logs
* Only people in balabit org can start kira tests
* If somebody is not in balabit group, an admin can start the tests

## Kira commands (type it as comment)
* **Test this please** -> This will force to start kira even if there was no changes in PR
* **Ok to test** -> start the tests created by someone who is not in balabit organization(only admins can do that)
* **Skip ci** -> do not start kira
* **Do perftest** -> This will start performance test (this won’t be started automatically)
* **Build packages please** -> Build distro packages (deb, rpm)

### Test related commands(key=value;)
* Use specific test branch: branch=branch name;
* Use specific test (or test suite): test=test path;
* Note the mandatory literal semicon (`;`) at the end of a comment!! 

### Examples
* @kira-syslogng test this please;
* @kira-syslogng test this please test branch=pzolee-test-jenkins;

* @kira-syslogng test this please test=functions/destination-drivers/file-destination-driver;

* @kira-syslogng test this please test branch=pzolee-test-jenkins; test=functions/destination-drivers/file-destination-driver/007-throttle.zts;
* @kira-syslogng do perftest
* @kira-syslogng build packages please

## Jobs
### Kira-starter
This job will detect if the PR changed and start the required sub-jobs.
It uses poll that means PR changes will be detected after 1-2 minutes. As the jobs are started in AWS spot instances, it can take + 5 minutes while the host is up.

Usually running the full tests takes ~20 minutes.

**Subjobs withing Kira-starter**

They compile syslog-ng with different compilers and run end to end tests.

### Performance test
This will start a performance test on the PR. It tests a lot of combinations with different sources (file and network) and destinations (file, network, python and so on) and log processors (like filters, parsers). For network source, it uses 10 simultaneous network connections, for file destination, it uses 1..10 simultaneous file destinations (macro in filename).

Run perftest if you really need, because it can take 1-2 hours

**It checks the following things during the heavy load:**
* There was no crash
* No message loss
* No (heavy) memory leak
* Statistics is correct

## Debugging (if a job failed)
* Kira starter (in commit status) -> click on details
* At the bottom, you can see the failed jobs.
![build failed](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-build-failed.png)
* Open one of the red jobs. Find the test result at the bottom.
![open failed](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-fails.png)
* Click on it, then find the failed test and open it

### Best pratices
* Always check the syslog-ng configuration (it is in **syslog-ng config in scope** part, but if not, find **file_put_contents line**, this will copy the syslog-ng conf)
* Find **wait_for_file lines** (most cases this line will fail)
* Find **insert_line_to_file** (most cases, this will generate the source content)
* If there are more failed jobs, check all of them:
  * if one of jobs is failed, it will terminate the others (in that case the other jobs will contain a java stacktrace)
  * if all of the jobs contains java stacktrace -> some internal jenkins error
  * if there is no test result: check the console output

### How to analyze if crash is detected
In that case, you can see the backtrace in the log
![bt](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-crash-backtrace.png)
and the configuration of syslog-ng and the last operations
![crash-config](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-crash.png)

### How to analyze "syslog-ng could not start" fail
In that case just check the syslog-ng configuration, and the received error message
![unable to start](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-unable-to-start.png)
### How to analyze if a test failed in some wait_for* function
Examples:
* Number of lines are different
![](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-fail3.png)
* Line does not match to pattern
![](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-wait-for-fail1.png)
* Stats counter found with wrong value:
![](https://github.com/pzoleex/syslog-ng-wiki/blob/master/screenshot-fail-stats.png)