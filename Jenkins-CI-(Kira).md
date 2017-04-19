URL:
https://ci.syslog-ng.com

Or there is direct link in the pull request in the commit status (for example: Kira — Build started, click on details)

Login:
Github authentication, read-only.

Kira commands (type it as comment):
* 1. start or restart the tests: `test this please`
* 1. skip (don't test): `skip ci`
* 1. start a PR test created by someone who is not in balabit organization(only admins can do that): `ok to test`

Example:
`@kira-syslogng retest this please`

test related commands(key=value;):
* use specific test branch: `branch=branch name;`
* use specific test (or test suite): `test=test path;`

Example:

`@kira-syslogng test this please test branch=pzolee-test-jenkins;`

`@kira-syslogng test this please test=functions/destination-drivers/file-destination-driver;`

`@kira-syslogng test this please test branch=pzolee-test-jenkins; test=functions/destination-drivers/file-destination-driver/007-throttle.zts;`