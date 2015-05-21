# Status

I have investigated the data that's available through the public test results API. Unlike the pipeline API, all of the data that's needed for the redesign is easily obtained without server modifications.

I created a mockup to crystallize several sketches and brainstorms. I will work to implement the first end-to-end prototype of the core visualization this weekend, then iteratively add more features in the remaining time of the quarter. You can see a picture of the mockup on the project's [README.md](https://github.com/CSE512-15S/fp-burg/).

# Related Work

* Build-oriented history and timelines. The de-facto standard here for many projects is [Buildbot](https://www.buildbot.net) and its default build-tracking interfaces. You can see examples for the [WebKit project](https://build.webkit.org) and [LLVM project](http://lab.llvm.org:8011/). These interfaces are primarily for tracking the status of pending builds, detecting problems with recently committed changes, and detecting problems with specific hardware instances that run tests. They do not expose per-test history.

# Project Plan

* [X] Investigate data sources for test history
* [ ] Create mockups of key widgets (TestHistory timeline and grid)
* [X] Look for some practical related work