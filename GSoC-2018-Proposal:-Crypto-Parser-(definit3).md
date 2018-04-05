# Introduction

## Crypto Parser

Syslog-ng is a log-management tool that can collect logs from wide range of sources and also  allows us to parse, classify and correlate logs and deliver them to various destinations.

Most log messages comes in unstructured form that makes them very difficult to process. To address this problem syslog-ng has various built-in parsers like syslog-parser, CSV parser, json parser, xml parser and several others. It even has a support of custom parser in python. **Crypto-Parser** will be a parser that can encrypt or decrypt the messages or parts of the messages based on the configuration file.



## Benefits to the Community

If the log-messages are in unencrypted form, it will make it vulnerable to unauthorised access. We can apply hash function to hide the message, but since hash functions are irreversible, even the authorised person will not be able to see the messages.
With the help of crypto parser we can resolve this problem.

* Crypto parser will encrypt messages or parts of the messages with a unique secret key, so that only the persons having that secret key will be able to decrypt the message. Others will be able to see only the encrypted parts of the messages and hence we can restrict the sensitive information to certain authorised persons.



## Why syslog-ng?

I have always been interested in information and cyber security. Being a computer science student, I am highly interested in cryptography and that’s why I would love to work with crypto parser project of syslog-ng. Implementing this project will really help me to widen my existing knowledge of this domain.

Also, our seniors introduced us to this open source community few months back and I absolutely loved it. That’s why I want to spend my summer working on an open source project and especially syslog-ng because this community was more than welcome to help newcomers like me to get started with the detailed guidance and now it’s my turn to work for the community.

# Goals  of the Project

The goal of the project is to create a completely functional crypto-parser module that will include 
* Encryption/decryption algorithm implementation using existing library such as openSSL.
* Writing unit tests.
* A good documentation file so that the user can easily understand how to use it.

### Stretched Goals :

If time permits, I would also like to implement multiple cryptographic algorithms.



# Implementation

Since, openSSL is already used in syslog-ng, I have planned to use it for the encryption/decryption part.

OpenSSL provides a single API that serves as an interface to all symmetric encryption algorithms: the EVP interface, which can be accessed by including openssl/evp.h. 

OpenSSL implements four common modes for block ciphers. Each of these modes can be used
with every block cipher in the library.
* ECB
* CBC
* CFB
* OFB



The exact algorithm and mode to be used can be decided during the community bonding period
after having detailed discussion about their pros and cons.



### Further Details about crypto-parser: 

With the use of syslog-ng configuration language, configuration is written into files. We will have to add new keyword for crypto-parser. For example, we can define ‘crypto-parser()’ for our new parser.


Crypto parser can have various options and flags such as: 

* **template()**

	*Description*:  By default, the parser will process the ${MESSAGE} part of the log message. To 		process other parts of a log message with the crypto parser, use the template() option.
    
    
*  **cipher()**

	*Description*: Expects the type of encryption with mode and key size. We can also
	implement multiple ciphers with different modes such as 3DES, RSA and
	others later on by this option.
	Example : cipher(aes_256_cbc) : selects aes encryption with cbc mode having key size of 256 									bits.


* **key()**

	*Description*: Expects the location of the file of secret-key. Number of Bits of provided
	secret-key should be same as selected in cipher() option. If the secret-key will be         	invalid, error message will be displayed during startup time.


Similarly, we will have to implement encryption and decryption options too. Several other options/features can also be implemented after discussion with the mentor.





Crypto parser must be defined in the syslog-ng OSE configuration file and used in the log statement.




##### Declaration: 

``` 
parser parser_name {
    crypto-parser(template()
 	 key()
    );
};
```
    
##### Example: Using a crypto parser

In the following example, the log line connects the source, the destination and the crypto_parser.

```
source mysrc {
        file("/myfolder/examplesrc");
};

destination mydest {
    file("/myfolder/exampledest");
};

parser crypto_parser {
       crypto-parser(cipher(aes_256_cbc)
       				 key("/myfolder/examplekey"));
};

log {
    source(mysrc);
    parser(crypto_parser);
    destination(mydest);
};
```

# Knowledge Areas Required

* **Syslog-ng**

	I have been using syslog-ng since last 1.5 months and have also
	contributed to the project in this period. I have complete
	understanding of the working of configuration of syslog-ng and
	overall syslog-ng in general.

* **Github**

	Proficient. 

* **Linux**

	Proficient. I have been using Linux for years.

* **C**

	Proficient. C being the first programming language that I learnt, I am quite comfortable         with it. I have been coding in C for years and have in depth knowledge of algorithms and 	    data structures.

* **Cryptography**

	Intermediate. I have done basic course on cryptography and I understand the various algorithms that 	is being used in the industry and know the maths behind it. Currently, I am learning to use openSSL 	library and implementing cryptography in practice.

* **Autotools & Cmake, Flex & Bison**

	Familiar. I will hold grasp of it really soon.







# Timeline

**March and April**
* Try out several parsers in practice to get in depth understanding.
* Familiarise myself with the codebase of syslog-ng.
* Study about pros and cons of various ciphers with different modes.
* Learn how to implement cryptography in practice.

**Community Bonding Period: April 23 - May 14**

* Increase the familiarity with syslog-ng.
* Increase the familiarity with the code base.
* Discuss with the mentor about which cryptography library and algorithm would be the best to use.
* Plan smaller details of the module.

**Week 1: 14 May - 20 May** 
* Discuss with the mentor about various options and flags that crypto parser will have.
* Plan on implementation procedure using the mentor’s feedback.

**Week 2-4: May 21 - June 10**
* Develop basic encryption and decryption part of the module with
minimal configuration.

**Week 5: June 11 - June 17**
* Code review and debugging of all the work till now.

**Week 6-7: June 18 - July 1**
* Implement various discussed options and flags of crypto parser.

**Week 8: July 2 - July  8**
* Code review, integration and testing of all the work till now. Also, buffer for uncompleted tasks.

**Week 9: July 9 - July 15**
* Write grammars, autotools and cmake files.
* Integrate the project.

**Week 10: July 16 - July 22** 
* Write documentation and debug code.

**Week 11: July 23 - July 29**
* Period for uncompleted work.


**Final Week: July 30 - August 6**
* Improve documentation.
* Final Release.




# About Me

I am Vivek, an undergraduate - sophomore year student studying Computer Science and Engineering at Indian Institute of Technology, Patna. I am passionate about programming and I love puzzle solving and Competitive Programming. I have done various different projects and have robust knowledge of several domains.

I am completely free this summer break and have no other work commitments and hence I can easily put 50 hours per week or even more , if required. Therefore, I think I can easily complete this project within the time period.

### Contributions to syslog-ng so far:

I have been contributing to syslog-ng since last 2 months in one way or another. I have been very active in gitter and I have also helped few newcomers. I have directly contributed to the project and also I have helped in improving documentation.

##### PRs created:
* [syslog-ng: 1897](https://github.com/balabit/syslog-ng/pull/1897)

* [syslog-ng: 1944](https://github.com/balabit/syslog-ng/pull/1944)

* [syslog-ng: 1958](https://github.com/balabit/syslog-ng/pull/1958)

* [syslog-ng-ose-guides: 29](https://github.com/balabit/syslog-ng-ose-guides/pull/29 )

* [syslog-ng-gitbook: 60](https://github.com/balabit/syslog-ng-gitbook/pull/60)

### Contact Information
**Name:** Vivek Raj

**Github:** [definit3](https://github.com/definit3)

**Email:** iamvrajj@gmail.com / vivek.cs16@iitp.ac.in

**Education:** Undergraduate, Bachelor of Technology,
      Computer, Science and Engineering, Indian Institute of Technology Patna.
      
**Location:** Patna, India ( GMT + 0530)

**Phone Number:** +91 7766899978

## References: 
[Syslog-ng documentation](https://syslog-ng.com/documents/html/syslog-ng-ose-latest-guides/en/syslog-ng-ose-guide-admin/html/chapter-intro.html) 