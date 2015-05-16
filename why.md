### Why Cypress?
- [Overview](#overview)
- [Goals](#goals)
- [FAQ](#frequently-asked-questions)
- [Screenshots](#screenshots)

## Overview

Testing is the essential bedrock of software, and I think we can all agree it's a must-have.  So why doesn't every web application come loaded with tests? There are many testing tools for the front end, but most if not all suffer from these crippling problems:

* Testing takes too long to initially setup
* Tests are often extremely brittle, and randomly break
* Running an entire test suite takes minutes, if not hours to complete
* Debugging across browsers is excruciatingly painful
* Error messages are obtuse, indirect, and take too long to debug
* Integration / Functional tests are coupled directly to the server
* Dealing with mock data, or fixtures, is non-existant or difficult
* Testing often occurs *after* features are built because they're impossible to TDD
* Unit testing Javascript is reasonably acceptable but unit testing alone does not verify your application actually works for real users
* Integration testing tools melt down on modern single-page Javascript applications
* Testing through a console is perfectly acceptable for a machine, but trying to debug screenshots or text is impossible because you're building a web application for users, not machines
* Selenium drivers differ in implementation details which means our code breaks across different browsers (sound familiar?)

Because of these reasons it's often difficult or impossible to test modern web applications. Often it takes longer to write a passing test of a feature, than to actually build the feature in the first place.

There is so much mental friction for writing tests, we just see it as another layer to cut through. Because testing is often brittle, we lose the confidence that they're delivering additional value.

Because of all of this additional complexity, most organizations have an entire QA department dedicated to these tasks.

Cypress aims to solve the biggest difficulties when it comes to testing web applications. It aims to reduce the mental effort required by working alongside your typical development workflow (in the browser), and allowing you to see your application at all times. This enables you to test while you develop since there is no context shift between testing and development.

## Goals

* Write your first test in less than 5 minutes
* Make testing the same as your normal development process
* Drive your application at all times with your tests instead of manual effort
* Provide the **easiest** most debuggable error messages ever
* Make dealing with `AJAX/XHR` ridiculously simple
* Provide cross-browser testing and debugging **without** leaving Chrome
* Instantly integrate any CI provider
* Work with every JS framework, current and future
* Work in all decently modern browsers `IE9+`
* Replace server side testing tools like `Capybara`
* Talk directly to your backend server for seeding / querying
* Require zero code changes to existing applications
* Never have to code or deal with `Selenium`
* Make writing tests an enjoyable / fun experience
* Encourage and demonstrate how to write good tests

## Frequently Asked Questions