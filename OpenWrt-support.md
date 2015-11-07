# Headline

World domination by running syslog-ng on SOHO wireless routers with OpenWrt/DD-WRT

# Intro

Our fridges or microwave ovens may not be running syslog-ng TODAY, but our home routers sure could!

To this day, these embedded systems have constituted an rsyslog-free niche. Built-in logging is done via the minimalistic busybox which isn't exactly full-featured, though it does offer basic TCP logging without the bells and whistles, however it is also said to be buggy at times.

Why not show the world how things are done properly? We could also show off some of our neat tricks at the same time.

Few years ago, we did have a bloated syslog-ng package on OpenWrt, but it went unmaintained and our architecture also changed. We need to get back on track and improve modularity to reach a greater audience.

You can vote on implementing this as soon as possible by [subscribing to the GitHub issue](https://github.com/balabit/syslog-ng/issues/759), joining the discussion or offer help. We could definitely find good puzzles for 2-6 people, so don't be shy.

For more information, you can also refer to [the wiki on OpenWrt support for syslog-ng](https://github.com/balabit/syslog-ng/wiki/OpenWrt-support).

# Picture

![D-Link DIR-300 wireless SOHO router](http://www.publicdomainpictures.net/pictures/30000/nahled/router.jpg)

![Drawn wireless SOHO router](https://openclipart.org/image/300px/svg_to_png/167055/wireless-router.png&disposition=attachment)

TODO: choose and compose one (two?) of these and put syslog-ng logo on their body, connect via lines

* https://openclipart.org/detail/129067/wireless-router
* https://openclipart.org/detail/167055/wireless-router
* https://openclipart.org/detail/16490/wireless-router
* https://openclipart.org/detail/191831/wifi-icon
* https://openclipart.org/detail/195048/wifi-available-coffee-shop
* http://www.pdclipart.org/displayimage.php?album=search&cat=0&pos=1
* http://www.publicdomainpictures.net/view-image.php?image=29417&picture=router
* ...

# Scope of the project

0. Assist syslog-ng & open source firmware in creeping into homes
0. Make syslog-ng friendlier to embedded systems

# Examples of competences/experience which can be put to good use

Note that if you have at least one or two of those mentioned below, you are already good to go - there's no need to know everything.

0. syslog-ng package building for Linux
0. Package building for OpenWrt
0. CI setup (Travis? Jenkins? drone.io?)
0. Syslog-ng development/maintenance
0. Refactoring non-trivial C code bases with (inter-)dependencies
0. C programming for glib factoring
0. C programming for SSL factoring/replacement
0. Autotools, Autoconf, Automake, Makefiles
0. Robert C. Martin's principles on Clean Code
0. Proper, secure use of crypto libraries
0. C size optimization/profiling/analysis
0. OpenWrt on extroot or tweaking NFS
0. OpenWrt's internal build system
0. How to get into the blood flow of the OpenWrt developers/community and how to stay there
0. User community building around OpenWrt or syslog-ng
0. OpenWrt solution deployment, designing and setting up networking and other configurations, monitoring
0. Setting up and configuring applications to demo cool use cases
0. Setting up a repository mirror
0. Manual testing at home on your hardware
0. All the above said but just for dd-wrt
0. Editing promotional video, making animation, editing images
0. Tech writing for wikis, blog and promo material
0. ... (your suggestions here)

# Prioritized steps of implementation

Of course, depending on the final team size and the affinity of the exact volunteers, a different path could be followed.

0. Building a fresh VM for OpenWrt 15.05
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
0. Size optimization by dependency refactoring (glib, SSL)
0. Size optimization by increased modularization (#defines, multiple choices of libraries, slice larger modules)
0. Adjust Linux CI to test various new configurations
0. Set up CI packaging & testing for *WRT
0. Mirror full point&click OpenWrt/DD-WRT images preconfigured for syslog-ng.
0. ... (your suggestions here)

# Links

0. Discussion on the first initiative https://github.com/balabit/syslog-ng/issues/759
0. Official OpenWrt docs http://wiki.openwrt.org/doc/howto/log.syslog-ng
0. Official DD-WRT docs https://www.dd-wrt.com/wiki/index.php/Logging_with_DD-WRT