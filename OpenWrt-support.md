# Prioritized steps of implementation

Of course, depending on the final team size and the affinity of the exact volunteers, a different path could be followed.

0. Set up an OpenWrt build environment
0. Examine old version of package
0. Set up old dependencies
0. Build the old version of the package
0. Set up or adjust dependencies for current version
0. Try to get the current version to build with the minimal feature set
0. Solve compilation and other environmental issues: probably takes some time and perhaps code adjustments will be needed
0. Set up a deployment recipe for extroot
0. Set up a reasonably meaningful test network using a wireless mesh and connect some plausible services
0. Size profile at a high level to see where we are currently and what needs to be done to fit 4MB flash
0. Size optimization by dependency refactoring
0. Size optimization by increased modularization (#defines)
0. Set up CI packaging & testing

# Examples of competences/experience which can be put to good use

0. Linux package building
0. OpenWrt package building
0. CI setup (Travis? Jenkins? drone.io?)
0. Syslog-ng development/maintenance
0. Refactoring non-trivial C code bases with (inter-)dependencies
0. C programming for glib factoring
0. C programming for SSL factoring/replacement
0. Automake, makefiles
0. Robert C. Martin's principles on Clean Code
0. Proper, secure use of crypto libraries
0. C size optimization/profiling/analysis
0. OpenWrt on extroot or tweaking NFS
0. OpenWrt's internal build system
0. How to get into OpenWrt's blood flow and how to stay there
0. Community building around OpenWrt or syslog-ng
0. OpenWrt solution deployment, designing and setting up networking and other configurations, monitoring
0. Setting up and configuring applications to demo cool use cases
0. All the above said but just for dd-wrt
0. ... (your suggestion here)

# Links

0. The first initiative https://github.com/balabit/syslog-ng/issues/759
0. Official OpenWrt docs http://wiki.openwrt.org/doc/howto/log.syslog-ng
0. Official DD-WRT docs https://www.dd-wrt.com/wiki/index.php/Logging_with_DD-WRT