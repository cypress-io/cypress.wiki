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

#### What kinds of applications can I test with Cypress?
Cypress was originally designed to be used in modern Javascript applications, but actually it fits in perfectly even on traditional server-side HTML based applications as well.

The API scales well in both situations, however there are certain commands which are useful primarily in Javascript based applications, and won't see much usage from traditional server-side applications.

Cypress enables you to pick the best testing strategy. You may choose not to involve the server for most tests (which is a good thing), and mock all requests/responses to and from the server. You may also choose to perform full-blown integration tests, where no data is mocked, and everything goes through the server. The implementation is completely up to you, the developer.

#### Does Cypress require me to change any of my existing code?
No. But if you're wanting to test parts of your application which are utterly un-testable, you'll need to refactor those. 

#### I'm still confused, how is this different than Karma, Capybara, Protractor, SauceLabs, etc?

#### If Cypress runs in the browser, doesn't that mean it's sandboxed?
Yes, technically; it's sandboxed and has to follow the same rules as every other browser (while its running in the bowser). That's actually a good thing because it doesn't require a browser extension, and it naturally works across all browsers (which enables cross-browser testing).

But there are certain downsides to this, which Cypress already addresses. The one major advantage Cypress has over every other solution is that it is **installed** on your local machine. So there is an app running which enables Cypress to do anything it wants outside of the browser transparently. This enables Cypress to do things outside of the browser sandbox and then report those results back to the browser.

The end result is that while Selenium-based tools run without certain browser restrictions, Cypress also bypasses those, while actually adding many features Selenium tools are incapable of achieving.

#### Since Cypress runs in the browser, how can it talk to my backend?
Regardless of which type of application you have, or plan to build, Cypress can communicate with the backend through one of its adapters. We are currently building adapters for:

* Ruby
* Node
* .NET 
* PHP

Each adapter will be made available in each language's package system, and will have separate repo's detailing the installation, configuration, etc. Using these adapters allows Cypress to pass messages to the backend for things like:

* Querying the database
* Seeding the database
* Requesting specific data
* Asking if emails were sent

As is the philosophy of Cypress, using these adapters should be painless and simple to install. Error messages will flow directly into browser, and you'll be able to diagnose / debug easily.

#### We use websockets, will Cypress work with that?
Yes.

#### Will Cypress work for my CI provider?
Yes.

#### We have the craziest most insane authentication system ever, will Cypress work with that?
If you're using some crazy thumb-print, retinal-scan, time-based, key-changing, microphone audial decoding mechanism to log in your users, then no, Cypress won't work with that.  But seriously, Cypress is a **development** tool, which makes it easy to test your web applications. If your application is doing 100x things to make it extremely difficult to access, Cypress won't magically make it any easier.

Because Cypress is a development tool, make your application accessible while in development mode. If you want, simply disable any crazy kind of authentication systems while you're in your testing environment. After all, that's why we have different environments! Normally you already have a development environment, a testing environment, a staging environment, and a production environment.  So simply expose the parts of your system you want accessible in each appropriate environment.

In doing so, Cypress may not be able to give you 100% coverage without you changing anything, but that's okay. Just use different tools to test the crazier, less accessible parts of your application, and let Cypress test the other 99%.

Just remember, Cypress won't make a non-testable application suddenly testable. It's on your shoulders to architect in an accessible manner.

#### Can I use Cypress to script user-actions on an external site like `gmail.com`?
No. There are already lots of tools to do that. Using Cypress to test against a 3rd party application makes no sense and isn't supported. It **may** work but the defeats the purpose of why it was created. You use Cypress *while* you develop **your** application, it helps you write your tests.