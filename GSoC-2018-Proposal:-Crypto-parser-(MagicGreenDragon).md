
## Syslog-ng

Syslog-ng is a log tool, that collect logs from various sources (such as the running system itself) and allow to process them with parsers, filters, and specialized modules before saving/sending them.

## Who I am?

I'm Daniele Giudice, a 3rd year student in the bachelor in Computer Science at “La Sapienza” University of Rome (graduation planned for October 2018).

Mainly my works are in Python, but I am also a good C/C++/Java programmer, thanks to personal interests and university projects. For further information on my projects, see my GitHub:

https://github.com/MagicGreenDragon

## Why I am here?

* I'm very interested in Cryptography and security in general, and I'm searching a real project to learn more in this field
* I want to support how can I open source projects, that I think is the best way to learn really how a problem can be solved
* The logging is the main way to save time in programming, so is important to have a valid and general tool to achieve this purpose

## The project

The project goal is to create a module that allow to encrypt/decrypt the log message (in whole or in part) with an available cryptographic algorithm (symmetric or asymmetric).

## Advantages

* An advantage (but already reached by the hash functions) to encrypt the log message is the confidentiality preserving, because a log can contains private information (passwords, emails, IP addresses, etc.) that should be kept private, so that the user can be able to store them securely.
* The main advantage of the new module is that all encrypted data can be decrypted, so the user can save the log on a public area, and only authorized people can decrypt it (sending the key to the receiver via secure channels or encrypt using the receiver public key). This is useful for example to send logs to a program developer when a secure log sharing system in missing.

## Knowledge areas

For the success of the project, in addiction to programming skills, I think that a fundamental knowledge is to think in general, because a module is used to solve more problem classes, and have to be adaptable and expandable.

In syslog-ng usage and configuration I am a beginner, but I'm improving.

Regarding to cryptography, I think that it is sufficient to know well how the main symmetric and asymmetric algorithms work, and use well known open-source C implementations of them (because they are tested and consolidated).

## Project timeline

23/04 - 14/05:

* Increase familiar with the mentor and the community.
* Improve my knowledge of syslog-ng usage and configuration.
* Learn how syslog-ng source code works and the basis to write a module.

14/05 - 28/05:

* Experimenting and playing around with the concepts related to the projects
* Implementing the module core

28/05 - 15/06:

* Core review/bug-fix
* Create a first working version
* Submit Phase 1 evaluation

15/06 - 02/07:

* Clean Phase 1 expected results
* Implement all remaining features

02/07 - 13/07:

* Module review/bug-fix
* Create a semi-definitive version
* Submit Phase 2 evaluation

13/07 - 30/07:

* Finish module implementation
* Massive module testing
* Write documentation

30/07 - 12/08:

* No specific tasks are planned for this time
    * If needed, complete tasks that require more time than originally planned
    * Review both the code and the documentation

13/08 - 14/08:

* Submit final version
* Submit final evaluation
