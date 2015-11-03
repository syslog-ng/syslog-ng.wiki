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