# Summary: 
Automate syslog-ng release via Python. The main idea is to create a Python module that creates a new release along with related documentation Github. Apart from pushing this release via Github, the module will also automate tasks like Building the source via OBS, Generation of Debian, Fedora packages and their testing.

# Motivation:
syslog-ng is a widely used tool with multiple contributors. As with every organization the basic motivation is to deliver the releases more often and more reliably. Manual release generation and deployment is the major hurdle in achieving this goal. It is also prone to error and unreliability because different users may interpret release instructions differently, leading to non-uniform release format.

DevOps is a concept that has been employed to automate deployments and we will be deploying relevant DevOps concepts (release automation to be specific) to syslog-ng as well. The core functionality will be implemented in a Python module with the possibility of utilizing Atlassian tools for uniformity and hardening.

# Project Breakdown:
Currently to release syslog-ng following steps are executed manually:
## Prepare Release:
        increase the version number
        generate changelog (collect contributors, closed issues, commit messages, and so on)
        tag syslog-ng release in GitHub
        prepare a release draft in GitHub
              attach changelog
              attach distribution tarball to the release draft
        create syslog-ng distribution tarball       
## Build:    
    upload distribution tarball to OBS project
    test the packages
    when OBS has succesfully finished the build, 
    publish the release (and also send a mail to the mail list)
    generate standalone Debian packages
    generate RPM packages
