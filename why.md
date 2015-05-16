### Why Cypress?
- [Overview](#overview)
- [Goals](#goals)
- [FAQ](#frequently-asked-questions)
- [Screenshots](#screenshots)

## Overview

Testing is the essential bedrock of software, and I think we can all agree it's a must-have.  So why isn't every web application fully covered with tests? There are many testing tools for the front end, but most (if not all) suffer from these crippling problems:

* Testing environments take too long to initially setup.
* Tests are often extremely brittle, and randomly fail.
* Running an entire test suite takes minutes, if not hours to complete.
* Debugging across browsers and browser versions is incredibly time consuming.
* Error messages are obtuse, indirect, and increase the time it takes to debug.
* Integration / functional tests are coupled directly to the server.
* Handling mock data, or fixtures, is difficult.
* Testing often occurs *after* features are built because there isn't an easy test-driven development (TDD) process available.
* Even though unit testing JavaScript is reasonably simple, unit testing alone does not verify your application is fully functioning for users.
* Integration testing tools have trouble handling complicated asynchronous logic that is found on most modern single-page JavaScript applications.
* Testing through a console is obscure and fails to give full visibility on the problems your users will face using your web application.
* Selenium drivers differ in implementation details which means code breaks across different browsers and browser versions.

These are just a few reasons why it's often difficult or impossible to test modern web applications. Often it takes longer to write a passing test for a feature, than to actually build the feature.

There is a lot of mental friction when writing tests. Testing just becomes another layer to cut through. Because testing is often brittle, we lose confidence that our tests are delivering any additional value.

Because of this complexity, most organizations have an entire Quality Assurance (QA) department dedicated to these tasks.

Cypress aims to solve the biggest difficulties when it comes to testing web applications. It aims to reduce the mental effort required to write tests. Cypress works in your typical development workflow (in the browser) and allows you to see your application while it's being tested. This enables you to practice TDD since there is no context shift between testing and development.

## Goals of Cypress

* Allow you to write your first test in less than 5 minutes.
* Make testing a process that works with your normal development process.
* Allow you to drive your application with your tests instead of manual interactions.
* Provide the **clearest**, most debuggable error messages ever.
* Make dealing with `AJAX/XHR` ridiculously simple.
* Provide cross-browser testing and debugging **without** leaving Google Chrome.
* Instantly integrate any Continuous Integration (CI) provider.
* Work with every JavaScript framework (current and future).
* Work in all most modern browsers (`IE9+`).
* Replace server side testing tools like `Capybara`.
* Allow you to communicate directly to your backend server for seeding / querying.
* Require zero code changes to your existing applications.
* Eliminate the need to code or deal with `Selenium`.
* Make writing tests an enjoyable / fun experience.
* Encourage and demonstrate how to write good tests.

## Frequently Asked Questions

#### What kinds of applications can I test with Cypress?
Cypress was originally designed to be used in modern JavaScript applications, but Cypress works perfectly on traditional server-side HTML based applications as well.

The API scales well in both situations, however there are certain commands which are useful primarily in JavaScript-based applications and won't see much use in traditional server-side applications.

Cypress enables you to pick the best testing strategy. You may choose not to involve the server for most tests (which is a good thing) and mock all requests/responses to and from the server. You may also choose to perform full-blown integration tests, where no data is mocked, and everything goes through the server. The implementation is completely up to you.

#### Does Cypress require me to change any of my existing code?
No. But if you're wanting to test parts of your application which are not decoupled and easily testable, you'll need to refactor those as you would for any testing. 

#### How is this different than Mocha, Karma, Capybara, Protractor, SauceLabs, etc?
Cypress is kind of a hybrid application/framework/service all rolled into one. It takes a little bit of each of those tools and brings them all together.

**Mocha** <br>
[Mocha](http://mochajs.org/) is a testing framework for JavaScript. Mocha gives you the `it`, `describe`, `beforeEach` methods. Cypress isn't **different** from Mocha, it actually **uses** Mocha under the hood. All of your tests will be written on top of Mocha's `bdd` interface.

**Karma** <br>
[Karma](http://karma-runner.github.io/) is a unit testing runner for JavaScript, which can work with either `Jasmine`, `Mocha`, or another JavaScript testing framework.

Karma also watches your JavaScript files, live reloads when they change, and is also the `reporter` for your tests failing / passing. It runs from the command line.

Cypress would essentially replace Karma because it does all of this and much more. 

**Capybara** <br>
Capybara is a `Ruby` specific tool which allows you to write integration tests for your web applications. In the Rails world, this is the *go-to* tool for testing your application. It uses `Selenium` or another headless driver under the hood to interact with browsers. It's API consists of commands which query for DOM elements, perform user actions, navigate around, etc.

Cypress would essentially replace Capybara because it does all of these things, and much more. The difference is that instead of testing your application in a gui-less console, you'd actually see your application at all times. You'd never have to take a screenshot to debug because all commands instantly provide you the state of the your application when each ran. Upon any command failing, you'll get a human-readable error explaining why it failed. There's no "guessing" to debugging.

In my experience, Capybara begins to melt down on complex Javascript applications. Additionally trying to TDD your application is virtually impossible. You often have to resort to writing it first (typically manually refreshing your browser after changes) until you get it working. From there you write tests, but lose the entire value of TDD. These tests often feel "tacked" on, especially when it becomes harder to write a passing test when you can just open up your browser and see that it is already working.

**Protractor** <br>
Protractor is basically the `Capybara` of the Javascript world. It provides a nice Promise-based interface on top of Selenium, which makes it easy to deal with async code. Protractor comes with all of the features of Capybara but essentially suffers from the same problems.

Cypress would essentially replace Protractor because it does all of these things, and much more. One major difference is that Cypress enables you to write your unit tests and integration tests in the same tool, as opposed to splitting up this work across both Karma and Protractor. Also Protractor is very much focused around `AngularJS`, whereas Cypress works with all JS frameworks. Protractor, because it's based on Selenium, is still pretty slow, and is prohibitive when trying to TDD your application. Cypress on the other hand will run at the maximum speed your browser and application are capable of serving and rendering, there is no additional bloat.

**SauceLabs** <br>
SauceLabs is a 3rd party tool which enables your Selenium-based tests to be run across a vast grid of browsers and operating systems. Additionally they have a JS Unit Testing tool which isn't Selenium focused.

SauceLabs also has a `manual testing` mode, where you can remotely control browsers in the cloud as if they were installed on your machine.

Cypress does not replace SauceLabs, in fact it compliments it. We are currently working on our own manual testing mode for browsers, but it is considerably different than what Sauce Labs provides. That is the only overlapping feature.

Cypress's API is written to be completely compatible with SauceLabs, even though our API is not Selenium based at all. At the end of the day, you'll simply be able to enter your SauceLabs API key directly into Cypress, and be able to run all of your tests across the entire grid of browser combinations / operating systems. The results are even made available directly into Cypress.

Ultimately SauceLabs and Cypress offer very different value propositions. SauceLabs doesn't help you write your tests, it takes your existing tests and runs them across different browsers and aggregates the results back to you.

Cypress on the other hand **helps** you write your tests. You'd use Cypress all day, building and testing your application, and then you'd use SauceLabs to ensure your application works on every browser.

The overlapping feature, **manually testing browsers** is different from a workflow perspective.

Currently, without Cypress, when you get back errors from SauceLabs, you would then proceed to **debug** your application in that specific browser. This is where manually testing comes in handy. You could do that from SauceLabs tool, which means you'd navigate to their service, and connect to your local server. You'd then make a code change, refresh, manually recreate the bug, and debug in the other browser (with the other browser's horrid debugging tools). This is tedious, and extremely time consuming. After fixing the bug you'd have to rerun across the entire grid again to see if anything else broke.

With Cypress, you'd still get back errors from SauceLabs, but instead of leaving Cypress, you'd use Cypress to create a manual session with that failing browser. Once connected to the other browser, you should see the error message from Cypress, and proceed to debug it. As you make code changes, all of your Cypress commands would drive this other browser. The end result is that you'd see and debug another browser from within Google Chrome, using the same interface you use while developing locally.

#### If Cypress runs in the browser, doesn't that mean it's sandboxed?
Yes, technically; it's sandboxed and has to follow the same rules as every other browser. That's actually a good thing because it doesn't require a browser extension, and it naturally works across all browsers (which enables cross-browser testing).

But Cypress is actually way beyond just a basic Javascript application running in the browser. That's one part, but it's also a `Desktop Application` running, it communicates with backend web services, and has language-specific adapters which are installed in your project.

All of these technologies together are coordinated and enable Cypress to work, which extends its capabilities far outside of the browser sandbox. Without these, Cypress would not work at all. While it's possible limitations may arise, these will be the minority. For the vast majority of your web development, Cypress will work just fine, and already **does** work.

#### Seriously, I know there are security restrictions for Javascript running in the browser!
Seriously, Cypress has already solved these issues transparently without it causing you to change anything in your application. Everything should just work. Even clearing all cookies from Javascript.

#### Since Cypress runs in the browser, how can it talk to my backend?
While you'll always write your tests in Javascript, it's often important to talk to your backend prior to a test running, or throughout a test, or even after a test finishes. Regardless of which type of application you have, or plan to build, Cypress can communicate with the backend through one of its adapters. We are currently building adapters for:

* Rails
* Node
* .NET 
* PHP

Each adapter will be made available in each language's package system, and will have separate repo's detailing the installation, configuration, etc. Using these adapters allows Cypress to pass messages to the backend for things like:

* Querying the database
* Seeding the database
* Requesting specific data
* Asking if emails were sent
* Anything else your backend needs to provide

As is the philosophy of Cypress, using these adapters should be painless and simple to install. Error messages will flow directly into browser, and you'll be able to diagnose / debug easily.

These adapters are completely optional and are only necessary if you intend to test through to your server. If you only write Javascript unit tests or mock request/responses you won't need these.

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