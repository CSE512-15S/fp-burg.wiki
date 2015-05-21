# Status

I have investigated the data that's available through the public test results API. Unlike the pipeline API, all of the data that's needed for the redesign is easily obtained without server modifications.

I created a mockup to crystallize several sketches and brainstorms. I will work to implement the first end-to-end prototype of the core visualization this weekend, then iteratively add more features in the remaining time of the quarter. You can see a picture of the mockup on the project's [README.md](https://github.com/CSE512-15S/fp-burg/).

# Related Work

A very common tool in the test automation space are interfaces showing the status of recent builds for specific commits and platforms. The de-facto standard here for many projects is [Buildbot](https://www.buildbot.net) and its default build-tracking interfaces. You can see examples for the [WebKit project](https://build.webkit.org) and [LLVM project](http://lab.llvm.org:8011/). These interfaces are primarily for tracking the status of pending builds, detecting problems with recently committed changes, and detecting problems with specific hardware instances that run tests. They do not expose per-test history.

TODO: adad Treeherder to previous paragraph https://treeherder.mozilla.org/#/jobs?repo=mozilla-inbound

TODO: War on Orange http://brasstacks.mozilla.com/orangefactor/?display=OrangeFactor&tree=trunk - shows number of flaky tests over time http://brasstacks.mozilla.com/orangefactor/?display=Bug&bugid=1137757&entireHistory=true&tree=trunk per bug

TODO: perf-o-matic  - test slowness over time? - webkit perf dashboard

TODO: Ouija - test slowness over time? http://54.215.155.53/grafana/index.html#/dashboard/file/webaudio.json

# Project Plan

* [X] Investigate data sources for test history
* [1/2] Create mockups of key widgets (TestHistory timeline and grid)
* [1/2] Look for some practical related work
* [ ] MVP for timeline widget
* [ ] Show grid of timeline per test+platform
* [ ] Filtering by test name
* [ ] Filtering by test result
* [ ] Poster Session Preparation
* [ ] Project Results Document