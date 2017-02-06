## 0.18.8 (02/05/2017)
Notes:
- We have documented the new commands, but are writing up a more comprehensive guide and adding recipes to show these API's in use.

Overview:
- We have officially implemented our [Sinon.JS](http://sinonjs.org/docs/) integration: adding [`cy.stub`](https://on.cypress.io/api/stub), [`cy.spy`](https://on.cypress.io/api/spy), [`cy.clock`](https://on.cypress.io/api/clock), and [`cy.tick`](https://on.cypress.io/api/tick). We've matched Sinon's API's by adding `sinon-as-promised` and `chai-sinon`. In addition we've added a command log display of these previously undocumented commands, fixed Sinon performance issues, and improved the display of assertion passes and failures.
- These new API's will work well in both `unit` tests and `integration` tests.

Features:
- You can now use [`cy.stub`](https://on.cypress.io/api/stub) and [`cy.spy`](https://on.cypress.io/api/spy) synchronously. These both match the Sinon API identically. We will display `stub/spy` calls in the command log and provide the call count, arguments, context, and return values when you click on the log. Stubs are automatically reset between tests.  Fixes [#377](../issues/377).
- We've added our own special aliasing flavor to [`cy.stub`](https://on.cypress.io/api/stub) and [`cy.spy`](https://on.cypress.io/api/spy). You can use the [`.as(alias)`](https://on.cypress.io/api/as) command and we will associate spy and stub invocations (the same way we do with XHR aliasing and route matching).
- We've added [`cy.clock`](https://on.cypress.io/api/clock) and [`cy.tick`](https://on.cypress.io/api/tick) which are both asynchronous methods to modify timers in your application under test. We automatically apply clock (even if you invoke it before your first [`cy.visit`](https://on.cypress.io/api/visit)) and will automatically reapply it after page load. [`cy.tick`](https://on.cypress.io/api/tick) will enable you to control the amount of time you want passed in your application. This is great for controlling *throttled* or *debounced* functions.
- `sinon-as-promised` is automatically applied under the hood which extends `sinon` and provides the `.resolves(...)` and `.rejects(...)` API's which makes it easy to stub promise returning functions.
- We support and display multiple sub spies when using sinon's `.withArgs(...)` function.

Misc:
- We've enhanced `chai-sinon` by improving the output during passes or failures. Fixes [#31](../issues/31).
- We've ripped out `sinons` terrible argument serialization in favor of our own.
- We no longer send `sinon` to the remote application under test. In other words you'll no longer see `sinon.js` being sent as a network request.
- Deprecated the undocumented `cy.agents` function, but it will continue to work and will be officially removed later.

## 0.18.7 (01/30/2017)
Bugfixes:
- Fixed regression in [`0.18.6`](#0186-01292017) that caused Cypress to fail when switching spec files when `baseUrl` was set in `cypress.json`. Fixes [#403](../issues/403).

## 0.18.6 (01/29/2017)
Features:
- We now launch Cypress tests directly to the `baseUrl` to avoid an initial page refresh when encountering the first [`cy.visit`](https://on.cypress.io/api/visit) command. This should help tests run faster. Fixes [#382](../issues/382).

Bugfixes:
- Uninstalling the last used browser no longer causes the [Desktop GUI](https://github.com/cypress-io/cypress-core-desktop-gui) to error and hang. Fixes [#371](../issues/371).
- Fixed issue where `stdout` would not be displayed on a completed `cypress ci` run. Fixes [#398](../issues/398).
- Fixed a longstanding issue in Cypress where logging in from another computer would kill the session on all other computers, and prevent you from accessing `cypress get:key` (amongst other things). Fixes [#400](../issues/400).

Misc:
- We now validate all of the configuration options set in `cypress.json` to ensure it has valid types. Fixes [#399](../issues/399).
- We now validate that `baseUrl` is accessible **prior** to running tests. This prevents a common situation where you may forget to boot your web server and have instantly failing tests. Fixes [#383](../issues/383).
- We now show the entire scaffolded tree of files when adding a brand new project. Fixes [#401](../issues/401).
- We display errors coming from `babel` with more helpful information now.
- Changed the [Desktop GUI](https://github.com/cypress-io/cypress-core-desktop-gui) to use `JWT` for authorization. **You will have to log in again**.

## 0.18.5 (01/08/2017)
Features:
- You can now disable `videoCompression` by passing `false` in `cypress.json` or env variables. In very long runs and on CPU throttled instances compression can take a considerable amount of time, possibly as much as 50% of the time spent running actual tests. Fixes [#372](../issues/372).

Misc:
- Improved performance when running headlessly by caching the last bundled spec. This prevents having the same spec file rebundled each time [`cy.visit`](https://on.cypress.io/api/visit) caused a full page navigation. You should see a moderate improvement in test run time. Fixes [#370](../issues/370).
- We are now capturing `stdout` and several other properties for use + display in our Dashboard on `cypress ci` runs.
- Enable [`cy.fixture`](https://on.cypress.io/api/fixture) to send an encoding for images other than forcing the default encoding of `base64`. Fixes [#373](../issues/373).
- Enable [`cy.route`](https://on.cypress.io/api/route) to pass an `encoding` parameter when using `fx:fixture` syntax. Fixes [#374](../issues/374).

## 0.18.4 (12/28/2016)
Bugfixes:
- Prevent [`cy.url`](https://on.cypress.io/api/url) from accessing the URL during transition phase and throwing an error. Fixes [#356](../issues/356).
- Stubbed functions now serialize correctly when switching domains on a [`cy.visit`](https://on.cypress.io/api/visit). Fixes [#354](../issues/354).
- Fixed a handful of scenarios and edge cases where cookies were not properly synchronized between external requests and the browser. This led to situations where cookies were either duplicated on requests, or were not sent. Fixes [#357](../issues/357) and [#361](../issues/361) and [#362](../issues/362).

Misc:
- [`cy.request`](https://on.cypress.io/api/request) now favors `baseUrl` config over remote origin when you do not pass a fully qualified URL. Fixes [#360](../issues/360).

## 0.18.3 (12/18/2016)
Features:
- There is now a [`cy.log`](https://on.cypress.io/api/log) command for displaying an arbitrary message and args. Useful for providing context while testing and debugging long tests. Fixes [#342](../issues/342).

Bugfixes:
- [`cy.title`](https://on.cypress.io/api/title) now uses the `document.title` property as opposed to querying for `<title>` elements in the `<head>`. Fixes [#331](../issues/331) and [#351](../issues/351).
- We now exit correctly (with status of 1) in the case of headless renderer crashes. Additionally we capture these errors properly, explain what happened, and link to external error document to suggest fixes. Fixes [#348](../issues/348) and [#270](../issues/270).

Misc:
- Improved headless performance, and added optimizations for early and often GC. 

## 0.18.2 (12/15/2016)
Bugfixes:
- Under the hood [`cy.visit`](https://on.cypress.io/api/visit) now sets an `Accept: text/html,*/*` request header to prevent some web servers from sending back `404` in the case where they required this header. Only a small % of servers would ever do this, but `webpack-dev-server` was one of them. Fixes [#309](../issues/309).
- [`cy.request`](https://on.cypress.io/api/request) now sends an `Accept: */*` request header by default too. Fixes [#338](../issues/338).

Misc:
- [`cy.request`](https://on.cypress.io/api/request) now includes more debugging information (related to headers) in the error output. Fixes [#341](../issues/341).
- When [`cy.request`](https://on.cypress.io/api/request) times out, we now output much better error messages including information about the request sent. Fixes [#340](../issues/340).

## 0.18.1 (12/11/2016)
Notes:
- There is a new [recipe showcasing these new features](https://github.com/cypress-io/cypress-example-recipes).
- We are adding several other recipes to show examples of all the ways you can use [`cy.request`](https://on.cypress.io/api/request) to improve your tests.

Features:
- [`cy.request`](https://on.cypress.io/api/request) can now have its automatic redirect following turned off by passing `{followRedirect: false}`. Fixes [#308](../issues/308).
- [`cy.request`](https://on.cypress.io/api/request) now has a `qs` option that automatically appends query params to the `url` property. Fixes [#321](../issues/321).
- [`cy.request`](https://on.cypress.io/api/request) now follows redirects exactly like a real browser. Previously if you `POST`ed to an endpoint and it redirected to a `GET` then [`cy.request`](https://on.cypress.io/api/request) would not follow it due to the `method` changing. It now follows method changing redirects by default. Fixes [#322](../issues/322).
- [`cy.request`](https://on.cypress.io/api/request) now accepts the `form` option which will convert the `body` values to urlencoded content and automatically set the `x-www-form-urlencoded` header. This means you can now use [`cy.request`](https://on.cypress.io/api/request) to bypass your UI and login with standard form values. Fixes [#319](../issues/319).
- When [`cy.request`](https://on.cypress.io/api/request) fails, it now outputs the full request / response information. This behaves more similar to [`cy.visit`](https://on.cypress.io/api/visit) failures. Fixes [#324](../issues/324).
- [`cy.request`](https://on.cypress.io/api/request) now prints **all** of the underlying HTTP request / response information into the Dev Tools' console (when clicking on the Command Log). This means that you will see everything you would normally see from the `Network` tab as if the request were made from the browser. We even print redirect information. Fixes [#325](../issues/325).

Bugfixes:
- Cypress' internal `babel` will no longer attempt to load your project's `.babelrc`. This helps avoid potential version conflicts. Fixes [#312](../issues/312).
- We no longer watch the `supportFile` while running headlessly. Fixes [#329](../issues/329).
- `watchForFileChanges` is now correctly respected in regards to watching all files, including the `supportFile`. Fixes [#336](../issues/336).
- There is no longer an error when scaffolding a new Cypress project. Fixes [#326](../issues/326).
- The Runner UI no longer appears to be "running" when there is a spec bundle error in the `supportFile`.
- Cypress now correctly exits when running headlessly in `linux` when the browser fails to connect. Fixes [#333](../issues/333).
- Cypress now correctly exits when running headlessly in `linux` when there is a spec bundle error. Fixes [#337](../issues/337).
- Cypress now retries up to 3 times for the browser to connect when running headlessly. The warning / error messages were also updated to be clearer. Partially addresses [#334](../issues/334).

Misc:
- Deprecated `failOnStatus` property for [`cy.request`](https://on.cypress.io/api/request) and renamed to `failOnStatusCode`. Fixes [#323](../issues/323). 
- Removed the `cookies` option from [`cy.request`](https://on.cypress.io/api/request) because cookies are now *always* get/set on requests. This option really never made any sense to have. Fixes [#320](../issues/320).
- Better data reporting when recording builds in CI.
- We now collect "global" errors that may prevent any tests from running. We will be displaying these in our future CI platform.

## 0.18.0 (11/27/2016)
Notes:
- We've created a new [example recipes repo](https://github.com/cypress-io/cypress-example-recipes) to show you common testing scenarios including how to use the new module support.

Summary:
- We've added automatic ES2015+, module, JSX, and CJSX support to all test files. This means you can use `require`, `import`, or `export` declarations to load other files. You can also use this to import your own application specific JavaScript modules and write unit tests for them. More of these details are yet to come. [See this issue](../issues/318).
- You can now use your regularly installed `node_modules` in your project to do things like utilizing [`lodash`](https://lodash.com/) for utility functions or extending [`chai`](http://chaijs.com/) with assertion plugins.
- Because we're now processing the spec files prior to handing them off to the browser, this means we will display problems like syntax errors when something in the processing goes wrong. Additionally, we print these out when running headlessly, so you're not stuck wondering what went wrong.

Breaking Changes:
- Previously, we auto-magically included all files within [`cypress/support`](https://on.cypress.io/guides/writing-your-first-test#section-folder-structure). This has now [gone away](https://on.cypress.io/guides/errors#section-the-supportfolder-option-has-been-removed) and we've simplified this to automatically including a single `cypress/support/index.js` file. That single file acts as the entry point meaning you should `import` or `require` the other support files you'd like to include. Although this is still "automatic" it's much less magical and we'll be updating all of our docs to reflect this. The purpose of `cypress/support` hasn't really changed, just the implementation of it has. We will automatically seed a `cypress/support/index.js` file for you (even on existing projects). The file location of `cypress/support/index.js` can be changed with the new [`supportFile`](https://on.cypress.io/guides/configuration#section-folders) option in your `cypress.json`. This feature can also be turned off by specifying `supportFile: false`.

Features:
- We now support ES2015+, modules, and JSX in all spec files. Fixes [#246](../issues/246).
- Spec files may now be written as `.js`, `.jsx`, `.coffee`, or `cjsx` files.
- Test files with JS syntax errors are now [handled](https://on.cypress.io/guides/errors#section-we-found-an-error-preparing-your-test-file) and we provide a GUI that points to the exact line/column number. Additionally we print these out when running headlessly and exit the process with `code 1`. Fixes [#293](../issues/293).

Misc:
- We improved the logic around when and if we scaffold files on a new project. We're much smarter about this and not generating these forcibly every time. Fixes [#285](../issues/285).
- Simplified handling of support files and made them less "magical". Fixes [#286](../issues/286).
- Renamed `supportFolder` to [`supportFile`](https://on.cypress.io/guides/configuration#section-folders) in `cypress.json`. We will automatically rename your `cypress.json` if this property was present on update.

## 0.17.12 (11/21/2016)
Bugfixes:
- You no longer have to log in again after updating. Fixes [#305](../issues/305).
- Updating in app now works again. Sorry about that. Fixes [#304](../issues/304).
- Headless frame rate is now correctly set to `20` instead of resetting back to `60`. Fixes [#303](../issues/303).
- We now automatically drop frames that the CPU cannot keep up with while video recording headlessly. Previously we would buffer all frames in memory and it was possible to exhaust all memory due to the way that streaming backpressure works. Fixes [#302](../issues/302).
- Fixed an edge case in the `driver` that could lead to memory leaks. This happened when Command Logs updated from previously run tests. Normally, in headless mode, we automatically remove references to purge memory after each test, but when logs were updated after this, their references were merged back in again and held onto forever. If you were seeing long Cypress runs die or eventually halt, this was likely the cause. We did extensive memory regression analysis on Cypress and could not find any more memory leaks. Fixes [#301](../issues/301).

Misc: 
- Improved `cypress run` and `cypress ci` headless output. Fixes [#306](../issues/306). 
- Improved performance by preventing `snapshots` from being taken during headless runs.

## 0.17.11 (11/16/2016)

Roadmap:
- The changes in version [`0.17.11`](#01711-11162016) below are in preparation for Cypress’ platform service: a portal where screenshots, videos, config, and logs of your builds are accessible.

**Our Upcoming View of Builds in the Desktop App**
![desktop](https://cloud.githubusercontent.com/assets/1271364/20360333/4ed80f7a-ac01-11e6-849a-cea67637dad4.png)

**Our Upcoming CI Portal**
![Portal Online](https://cloud.githubusercontent.com/assets/1271364/20360298/305b6f6a-ac01-11e6-94e9-6a8264002fa3.jpg)

Overview:
- [`cypress ci`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-) now uploads build assets to our servers after a test run completes. Additionally, it tracks the `config` settings used during the build and tracks each individual test failure.
- If you do *not* want these assets to be tracked by Cypress, you need to switch to using [`cypress run`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-). We will happily remove any build assets that are accidentally uploaded to us during the update transition.
- **Read about the differences between [`cypress ci`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-) and [`cypress run`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-) in our [docs](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-).**

Features:
- We now record videos during a headless run with both [`cypress ci`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-) and [`cypress run`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-). Fixes [#229](../issues/229).
- After completing [`cypress ci`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-), we now upload build assets (such as `screenshots` and `videos`) to be used in our upcoming admin interface. This will enable you to review assets without having to touch your CI server. Fixes [#292](../issues/292).

Misc:
- We've redesigned the headless run `stdout` to give you more details of the run, the stats after the run, what screenshots were taken, the video that was recorded, compression settings for the video, uploading asset progress, etc.
- Screenshot names now include their parent titles, and invalid file system characters are scrubbed. Fixes [#297](../issues/297).
- We no longer artificially restrict the environment [`cypress ci`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-) can run in. It can now run *anywhere*. Fixes [#296](../issues/296).
- We removed scaffolding any directories on a new project (when running headlessly). Fixes [#295](../issues/295).
- [`cypress run`](https://docs.cypress.io/docs/continuous-integration#section-what-is-the-difference-between-cypress-run-and-cypress-ci-) no longer prompts the user for any kind of interaction, thus enabling you to use this in CI if you choose to do so. Fixes [#294](../issues/294).
- There is a new [configuration](https://on.cypress.io/guides/configuration) property called: `trashAssetsBeforeHeadlessRuns` that is set to `true` by default and will automatically clear out screenshots + videos folders before each run. These files are not deleted, they are just moved to your trash.
- There are several new [configuration](https://on.cypress.io/guides/configuration) properties for video recording: `videoRecording`, `videoCompression`, and `videosFolder`.

## 0.17.10 (11/07/2016)
Bugfixes:
- Fixed switching between two different spec files from the desktop app causing `document.domain` to be wrong. Fixes [#276](../issues/276).
- Fixed inserting the string `null` into [`cy.request`](https://on.cypress.io/api/request) urls when providing a `baseUrl` in `cypress.json` while origin could not be determined. Fixes [#274](../issues/274).
- Fixed incorrect error message on reverse visibility assertions. Fixes [#275](../issues/275).

Misc:
- We've improved the way we inject content into `<html>` responses by filtering the underlying HTTP request headers. We no longer inject content into templates which were loaded via XHR. Fixes [#257](../issues/257) and [#288](../issues/288).

## 0.17.9 (10/22/2016)
Bugfixes:
- Cypress now applies cookies to the browser which were cleared between redirects. Fixes [#224](../issues/224).
- Snapshots now work even when `<html>` tag has invalid attributes. Fixes [#271](../issues/271).
- Cypress no longer crashes on initial `cy.visit` when the 3rd party webserver never ends the response. Fixes [#272](../issues/272).

Misc:
- Changed default [`responseTimeout`](https://on.cypress.io/guides/configuration#section-timeouts) from `20000` to `30000`
- Changed default [`pageLoadTimeout`](https://on.cypress.io/guides/configuration#section-timeouts) from `30000` to `60000`
- The internal Cypress proxy now forcibly responds to requests taking longer than `responseTimeout`. Currently this sends back `text/html` with the `ETIMEDOUT` error, but this likely needs to be configurable. The reason we are now forcibly applying timeouts is to prevent `socket pooling exhaustion` where tests are running and a 3rd party server never responds to the request.

## 0.17.8 (10/13/2016)
Bugfixes:
- Fixed `opener of undefined` errors due to `page load` events causing snapshots prior to the `load` event of the remote application. Thanks to everyone who helped pitched in on this one! Fixes [#258](../issues/258).
- Cypress now correctly sets cookies with `expirationDate` in the past. Chrome did not handle these cookies as documented and our code did not take this into account. We also added a lot more `e2e` tests around this behavior. Fixes [#266](../issues/266).
- We are now taking additional precautions to prevent Cypress from trashing the wrong folder during an upgrade (with an open project). This was actually fixed in `0.17.7` but the problem was is that during an update, the new version (which was fixed) was still being passed the wrong arguments from the older (broken) application. We've now upgraded `0.17.8` to detect this, and just use the expected default install location of Cypress. If you're concerned, just *close* your currently open project before updating. Fixes [#265](../issues/265).

Misc:
- When an in app update fails in `linux` we now provide instructions on how to manually update Cypress.
- We now properly take the `maxAge` cookie flag into account and give it preference over the `expires` flag as per the cookie spec.

## 0.17.7 (10/12/2016)
Features:
- There is now a new [`chromeWebSecurity`](https://on.cypress.io/guides/configuration#section-browser) option you can set in `cypress.json` to turn off Chrome's Web Security features. We've written a brand new reference that details why and how you could use this. [Cypress Web Security](https://on.cypress.io/guides/web-security). This option can be used for accessing `cross origin` `<iframes>` or if your application needs to test navigation across super domains. Fixes [#262](../issues/262).

Bugfixes:
- We now capture `cross origin` errors correctly instead of these showing as `Uncaught DOMExceptions` in the console. Fixes [#261](../issues/261).
- We no longer trash the wrong folder on OSX in-app updates (when a project is open). Sorry about this! Fixes [#260](../issues/260).
- [`cy.visit`](https://on.cypress.io/api/visit) urls with domain-like segments (which weren't actually the domain) no longer cause Cypress to think you're trying to navigate to a different superdomain. Fixes [#255](../issues/255).

## 0.17.6 (10/04/2016)
Features:
- Snapshots will now be *pinned* when clicking on a command in the Command Log. This enables you to inspect the state of the DOM when the snapshot was taken. We've given you a new series of controls for turning off the element highlighting and hitboxes. Additionally we've given you the ability to manually click through each named snapshot when there are multiple states (like before and after). Fixes [#247](../issues/247).

Bugfixes:
- Fixed a regression where tests that failed outside of a hook would incorrectly indicate themselves as a `before each` hook. In addition, in the default `spec`, reporter will now display the test name when a hook was the source of failure. Fixes [#253](../issues/253).
- Fixed a deployment bug in the `core-desktop-gui`.
- We now prevent [`cy.visit`](https://on.cypress.io/api/visit) from accidentally snapshotting twice.

Misc:
- [`cy.request`](https://on.cypress.io/api/request) and [`cy.visit`](https://on.cypress.io/api/visit) now correctly send `User-Agent` headers based on the current open browsing session. Fixes [#230](../issues/230). 

## 0.17.5 (10/02/2016)
Features:
- We've added `JUnit` as a valid [built-in reporter](https://on.cypress.io/guides/reporters). Fixes [#178](../issues/178). 
- You can now [add or write your own custom reporters](https://on.cypress.io/guides/reporters). This means you can `npm install xyz-mocha-reporter` and we'll automatically correctly `require` that package. Alternatively you can write your own `xyz-custom_reporter.js` file. Fixes [#231](../issues/231). 
- The `reporter` can now be resized. We persist this state locally so it should "stick" between browser launches / app restarts. Fixes [#204](../issues/204). 
- Cypress now "remembers" the last browser you had open and will suggest opening that whenever a project is opened. Addresses [#193](../issues/193).
- Instead of seeing `Script error.` - cross origins script errors are now handled specially and we throw a very long and exciting error explaining what just happened. Fixes [#241](../issues/241). 
- When uncaught errors are thrown in hooks we now indicate Mocha's behavior as part of the error - that it is skipping the remaining tests in the current suite. Fixes [#240](../issues/240). 

Bugfixes:
- The reporter now more intelligently scrolls to prevent commands from being cut off. Useful in screenshots / video recording. Fixes [#228](../issues/228). 
- We've improved the logic of how snapshots are restored so that it does not break the CSS when there were full page navigations in the test and the CSS changed. Fixes [#223](../issues/223). 
- Iframes are now correctly handled when we restore snapshots. Previously, we removed iframes which would change the page layout and the hitboxes' coordinates we drew were wrong. Now we insert iframe placeholders that prevent the page layout from changing. Fixes [#234](../issues/234). 
- Snapshot hitboxes no longer incorrectly draw for elements that are hidden. Fixes [#251](../issues/251). 
- Fixed a bug that caused commands to time out on subsequent tests whenever there was an uncaught error + an assertion conflict. Fixes [#238](../issues/238). 
- Fixed an edge case where assertions would incorrectly associate to a previously run assertion. Fixes [#252](../issues/252). 
- Cypress commands now correctly execute in `after` and `afterEach` hooks on a failed test. Previously they would only run on passing tests. Fixes [#203](../issues/203). 

Misc:
- We've bypassed Mocha's default uncaught error handling and replaced it with something much better - actually using the thrown error instances instead of creating a new arbitrary one. This means you'll see better stack traces on uncaught errors. Fixes [#193](../issues/193). 
- We've bypassed Mocha's default uncaught error handling in a `hook`. Normally this immediately ends the run. Instead we are skipping the remaining tests in the current suite. This prevents skipping potentially dozens or hundreds of tests downstream that are typically unrelated to the hook failure.
- We've updated `cypress-cli` package to `0.12.0`. You will need to download this new CLI version if you want to pass `--reporter-options`.
- Bumped the internal version of `mocha` from `2.2.1` to `2.4.5`.

## 0.17.4 (09/12/2016)
Breaking Changes:
- Using subsequent [`cy.visit`](https://on.cypress.io/api/visit)'s *in the same test* will not necessarily force a full page refresh. If all that changed was the hash of a url, then the hash changes will take affect **without** a full page refresh. This matches the behavior of a real browser. Previously [`cy.visit`](https://on.cypress.io/api/visit) always forced a full page refresh and this was not correct.

Features:
- Using [`cy.visit`](https://on.cypress.io/api/visit) now acts *exactly* how modifying the URL in a real browser works. This means that if you visit a url with a hash in it, instead of forcing a full page refresh, it will now simply modify the hash route as if you had manually changed it. This more accurately reflects real user behavior. Previously this was impossible to do with Cypress other than manually altering `window.location.hash`

Bugfixes:
- Fixed a regression in `0.17.2` which caused **separate** tests that were visiting the same URL not to actually visit the new URL and eventually time out. We've updated some of our internal QA processes around this because we rarely have regressions and they are a pretty big deal. Fixes [#225](../issues/225). 
- Fixed displaying `(null)` contentType when a [`cy.visit`](https://on.cypress.io/api/visit) returned a `404` status code. We now only display `contentType` when one exists.

## 0.17.3 (09/11/2016)
Features:
- When `visible` assertions such as `should('be.visible')` fail we now print the reason Cypress thought the element was invisible. Matches what Cypress prints out when attempting to interact with invisible elements. Fixes [#221](../issues/221). 

Bugfixes:
- Prevent `Host` header from having its port appended when request was for port `80` or `443` which lead to 3rd party reverse proxy problems such as with `zeit.co` hosting. Fixes [#222](../issues/222). 
- Send valid http response errors, and display new lines correctly. Fixes [#218](../issues/218). 
- Correctly inject on `5xx` http response codes. Fixes [#217](../issues/217). 
- Correctly inject on `4xx` and other bad http response codes when using Cypress as the file server. Fixes [#219](../issues/219). 
- Correctly inject on `gzip` errors from 3rd party servers doing dumb things. Fixes [#220](../issues/220). 

## 0.17.2 (09/06/2016)
Notes:
- After this update if you are seeing `<iframe>` origin errors **please let us know** by [opening an issue](https://github.com/cypress-io/cypress/issues/new?body=**Description**%0A*Include%20a%20high%20level%20description%20of%20the%20error%20here%20including%20steps%20of%20how%20to%20recreate.%20Include%20any%20benefits%2C%20challenges%20or%20considerations.*%0A%0A**Code**%0A*Include%20the%20commands%20used*%0A%0A**Steps%20To%20Reproduce**%0A-%20%5B%20%5D%20Steps%0A-%20%5B%20%5D%20To%0A-%20%5B%20%5D%20Reproduce%2FFix%0A%0A**Additional%20Info**%0A*Include%20any%20images%2C%20notes%2C%20or%20whatever.*%0A). We will screen-share with you to diagnose the issue. We're no longer aware of any situation where this should happen, so if you're experiencing these bugs, please help us track them down.

Features:
- Attempting to [`cy.visit`](https://on.cypress.io/api/visit) a non `text/html` resource will now throw a specific error message instead of bombing on page injection with an `<iframe`> origin error. You have to visit actual `html`, you cannot visit something like a `.json` or `.png`. If you're wanting to visit an API route on your backend that does something like set cookies (thus avoiding loading your UI) you can just use [`cy.request`](https://on.cypress.io/api/request) for this since it will now automatically get and set cookies under the hood. Fixes [#211](../issues/211).

Bugfixes:
- Fixed a regression in `0.17.1` that was incorrectly setting `Cache` headers. This *could* cause a situation where you received an `<iframe>` origin error. Additionally we now set `No-Cache` headers whenever we inject content, but otherwise respect the headers coming from web servers. When using Cypress as the file server, we set `etags` but prevent caching.
- Most likely fixed a bug that was crashing Cypress due to `Cannot set headers after they've been sent`. We were unable to write a test for this since we could not recreate the error, but analyzed how it *may* happen and fixed the code there. [Open an issue](https://github.com/cypress-io/cypress/issues/new?body=**Description**%0A*Include%20a%20high%20level%20description%20of%20the%20error%20here%20including%20steps%20of%20how%20to%20recreate.%20Include%20any%20benefits%2C%20challenges%20or%20considerations.*%0A%0A**Code**%0A*Include%20the%20commands%20used*%0A%0A**Steps%20To%20Reproduce**%0A-%20%5B%20%5D%20Steps%0A-%20%5B%20%5D%20To%0A-%20%5B%20%5D%20Reproduce%2FFix%0A%0A**Additional%20Info**%0A*Include%20any%20images%2C%20notes%2C%20or%20whatever.*%0A) if you see this error, it will be obvious since Cypress will literally crash.
- We stopped minifying `vendor.js` (for real this time). More optimizations to come around this.
- Prevented accidentally setting `domain` cookies when they were really `hostOnly` cookies, thus duplicating the number of cookies sent on requests. Kudos to [@bahmutov](https://github.com/bahmutov) for finding this one. Fixes [#207](../issues/207).
- Fixed some edge cases in `cypress-core-extension` where it threw errors when attempting to `executeScript` on a tab with `about:blank` or `chrome://` urls.
- We've fixed some underlying issues with [`cy.go`](https://on.cypress.io/api/go) while running headlessly. It always worked fine in real Chrome. Previously there were some situations where it would not navigate forward / back correctly.

Misc:
- No longer force [`cy.visit`](https://on.cypress.io/api/visit) to navigate to `about:blank` prior to navigating to the real url. Fixes [#208](../issues/208).
- [`cy.writeFile`](https://on.cypress.io/api/writefile) can now accept an empty string. Fixes [#206](../issues/206).
- Improved error messages for [`cy.readFile`](https://on.cypress.io/api/readfile) and [`cy.writeFile`](https://on.cypress.io/api/writefile).
- The full file path is now included in console output for [`cy.readFile`](https://on.cypress.io/api/readfile) and [`cy.writeFile`](https://on.cypress.io/api/writefile).
- The [Kitchen Sink](https://github.com/cypress-io/cypress-example-kitchensink) and `example_spec.js` have been updated to reflect the newest changes and features of `0.17.1`.

## 0.17.1 (08/31/2016)
Features:
- You can now pass keyboard modifiers such as `ctrl`, `cmd`, `shift`, and `alt` to [`cy.type`](https://on.cypress.io/api/type). In addition we've added support for not "releasing" these keys so they can affect other actions such as [`cy.click`](https://on.cypress.io/api/click). Addresses [#196](../issues/196).
- You can now type into the `<body>` or `document` as opposed to previously *having* to target a valid focusable element. This is useful in situations where you're testing keyboard shortcuts and do not want to target a specific element. Addresses [#150](../issues/150).
- There is a new command [`cy.readFile`](https://on.cypress.io/api/readfile) that reads files on your file system and changes the subject to the contents. Addresses [#179](../issues/179).
- There is a new command [`cy.writeFile`](https://on.cypress.io/api/writefile) that creates and/or writes contents to files on your file system. Addresses [#179](../issues/179).

Bugfixes:
- [`defaultCommandTimeout`](https://on.cypress.io/guides/configuration#section-timeouts) now works correctly. The driver was still referencing the old `commandTimeout` value.
- The `__cypress.initial` cookie should now be removed during any [`cy.visit`](https://on.cypress.io/api/visit), which should fix some edge cases with the proxy accidentally injecting content when it shouldn't. We also added a ton more e2e tests covering these edge cases and other behavior.
- The proxy now restricts it's injection to only `Content-Type: text/html` headers so it will not accidentally inject into the wrong responses.

Misc:
- All [`cy.fixture`](https://on.cypress.io/api/fixture) extensions are now supported and Cypress will no longer throw on extensions it doesn't recognize. For known fixture extensions we'll continue to apply a default `encoding` and for everything else it will default to `utf8`. Fixes [#200](../issues/200).
- [`cy.fixture`](https://on.cypress.io/api/fixture) now accepts `encoding` as a 2nd optional argument.
- We now display a keyboard 'modifiers' column when clicking on a [`cy.type`](https://on.cypress.io/api/type) in the Command Log.

## 0.17.0 (08/30/2016)

Overview:
- The desktop application has been completely redesigned. We have moved from a tray application to a standard dock application. The list of projects is now in the same window as the list of tests in a project. As each test runs, the application highlights the currently running spec and displays the browser version running. The configuration of a project is now displayed in it's own tab. There is now a Desktop Menu where you can logout, check for updates, or view help links.
- The test [runner](https://github.com/cypress-io/cypress-core-runner) has been rebuilt from the ground up in [React.js](https://facebook.github.io/react/). The left side of the runner called the [reporter](https://github.com/cypress-io/cypress-core-reporter) is now a separate application. This, as well as other changes, markedly improved the performance of running tests. *Your tests will now run faster.* This will also enable you to test your application in full screen. Additionally this paves the way for being able to spawn multiple browsers at once and synchronize testing across them. This also means we'll be able to support mobile browsers. The UI for doing this hasn't been implemented but the vast majority of the work to accomplish this is done now.
- We have rewritten the entire proxy layer of the Cypress server to finally fix all the problems with CORS.

Breaking Changes:
- You cannot [`cy.visit`](https://on.cypress.io/api/visit) two different super domains within a single test. Example: `cy.visit("https://google.com").visit("https://apple.com")`. There shouldn't be any reason you ever need to do this in a single test, if you do, you should make these two separate tests.

Features:
- **All CORS related issues should finally be fixed now.** Cypress now internally switches to the domain that you used in your [`cy.visit`](https://on.cypress.io/api/visit). This means that the correct domain will display in the URL based on the application currently under test. Your application's code will run under the current domain at all times. Previously we implemented an endless amount of hacks and internal translations to figure out the domain you were *supposed* to be on without actually being on the domain. This caused code to behave different and caused subtle issues. Those issues should now be resolved. The entire proxy layer has been rewritten to handle all `https` certificates flawlessly, continue to inject (even on `https` pages), and still know when to automatically bypass injection so you can open other tabs while testing in Cypress. These new proxy changes also unlock the ability to do things like whitelisting or blacklisting specific 3rd party domains, or even be able to stub not just XHR's but any kind of `HTTP` request.
- `window.fetch` now works correctly. Stubbing these does not yet work but it is now possible for us to implement stubbing in a future version. Addresses [#95](../issues/95).
- The list of tests now automatically refresh when test files are renamed, deleted, or added. In addition, because the list of tests is now displayed in the desktop application, we now synchronize the state of the current running spec.
- [`cy.visit`](https://on.cypress.io/api/visit) has better error messages. Cypress now programmatically determines why a [`cy.visit`](https://on.cypress.io/api/visit) failed and gives you a ridiculously accurate error message. Addresses [#138](../issues/138).
- [`cy.visit`](https://on.cypress.io/api/visit) now displays redirects and any cookies set.
- The currently running test is now scrolled into view. This behavior can be turned off by scrolling in the command log or selecting to disable auto-scroll at the top of the command log. Addresses [#194](../issues/194)
- Tests in the Command Log now automatically expand when specific commands take longer than `1000ms` to run. Previously when running more than 1 test we did not expand commands until a test failed. Now they will be expanded and automatically collapsed whenever a single command is taking a long time to finish.
- We now have full blown subdomain support. This means you can now navigate to a subdomain either directly via a [`cy.visit`](https://on.cypress.io/api/visit) or by navigating in your application naturally (such as clicking an `<a>`).
- [`cy.request`](https://on.cypress.io/api/request) now attaches and sets cookies transparently on the browser. Even though the browser will not physically make the request, we automatically apply outgoing cookies *as if* the browser had made the request. Additionally we will automatically *set* cookies on the browser based on the response. This means you can use [`cy.request`](https://on.cypress.io/api/request) to bypass not just CORS but handle things like automatically logging in without having to manually perform these actions in the UI.
- We now handle `HTTP` request errors much better. Previously if your web server sent us back a `4xx` or `5xx` response we would automatically send back a `500`. Now we transparently pass these through.
- Improved dozens of error messages.
- [`cy.debug`](https://on.cypress.io/api/debug) output has been improved, and you can now easily inspect the current command's subject.
- Clicking the URL in the header of the runner now opens that URL in a new tab.

Bugfixes:
- Fixed URL proxy issue with subdomains. Fixes [#183](../issues/183).
- Viewport size maximum has been decreased from `3001px` to `3000px` and minimum has been increased from `199px` to `200px` to match error messages. Fixes [#189](../issues/189)
- Websockets are now correctly proxied through `https` and through subdomains different than the current domain under test.
- Stopped [`cy.debug`](https://on.cypress.io/api/debug) from accidentally mutating subjects.
- Cypress now correctly injects and handles pages which are missing a `<head>`, a `<body`>, or even an `<html>` tag. Previously it would bomb on pages missing these tags.
- All commands with a long message (such as assertions) are automatically scaled down in font size and truncated properly. In addition, assertions will correctly bold the `expected` and `actual` values.

Misc:
- [`cypress run`](https://github.com/cypress-io/cypress-cli#cypress-run-1) no longer requires being logged in.
- Renamed configuration option `commandTimeout` to [`defaultCommandTimeout`](https://on.cypress.io/guides/configuration#section-timeouts). Cypress will transparently rewrite this if you have it in your `cypress.json`, so you don't have to do anything.
- Renamed `onConsole` and `onRender` Command Log options to `consoleProps` and `renderProps`. We still support the older property names for backwards compatibility.
- Added support for a command's `message` or `renderProps.message` to use markdown.
- The default value of `port` within a project's global [configuration](https://on.cypress.io/guides/configuration) has changed from `2020` to now being a random open port. You can still configure a specific `port` if needed within the [configuration](https://on.cypress.io/guides/configuration).
- We have upgraded the `Chromium` that runs headlessly on `cypress run` to version `51`.
- The internal version of `node` which is built into Cypress is now `6.1.0`.
- Cypress `.js` files are no longer minified to make them easier to debug.
- We are cleaning up internal `__cypress` cookies more so they won't get in the way of testing your application.
- We now opt into `gzip` handling instead of forcing requests to omit it.
- The runner is now responsive. It will correctly scale down URLs on smaller screen sizes instead of looking completely broken in CSS. We also designed a much better loading indicator.
- Added button to the reporter that focuses the Desktop GUI and shows the list of tests.
- The reporter now updates the duration every `100ms` instead of only when a test changes.
- In the reporter, suites that are pending or contain only pending tests have the blue "pending" indicator on the left instead of the white "processing" indicator.

## 0.16.5 (07/31/2016)
Bugfixes:
- Force exit codes that are `null` to `0`. Fixes [#184](../issues/184).

## 0.16.4 (06/17/2016)
Bugfixes:
- Fixed regression caused by `0.16.2` where a failed [`cy.contains`](https://on.cypress.io/api/contains) would not be cancelled and would continue to run and display failed assertions in between test runs (without a full page refresh). Fixes [#174](../issues/174).

## 0.16.3 (06/17/2016)
Features:
- [`cy.route`](https://on.cypress.io/api/route) now accepts string glob patterns using [minimatch](https://github.com/isaacs/minimatch) under the hood. This means you can more easily route dynamic urls without using `regex`. Example: `cy.route("POST", "/users/*/comments", {})`
- [`Cypress.minimatch`](https://on.cypress.io/api/cypress-minimatch)  is now exposed so you can easily test globbing patterns.
- [`cy.type`](https://on.cypress.io/api/type) can now be used on non-input elements that have a `tabindex` attribute. Key events will fire but no text content will change and no input based events fire. Fixes [#172](../issues/172).
- There is now an [`ignoreTestFiles`](https://on.cypress.io/guides/configuration) configuration option that accepts an array of `glob` patterns. This enables you to ignore extraneous spec files that may be created during a build process. The default pattern is `*.hot-update.js` which will ignore dynamically generated webpack hot module swapping files. Fixes [#159](../issues/159).

Bugfixes:
- Fixed a bug where Cypress could get into a weird state and continuously error due to the `before:log` event not being properly disposed. Fixes [#173](../issues/173).
- Fixed a bug where invalid UTF-8 characters were being set in XHR headers which caused XHR's to fail. We now properly encode and decode all values. Fixes [#168](../issues/168).
- Nested directories under `cypress/support` no longer cause a `500` when tests run. This was due to Cypress not ignoring directories and trying to serve them as regular files. Fixes [#163](../issues/163).
- Fixed situations where 3rd party libraries (such as [New Relic](https://newrelic.com/) were instrumenting XHR's identical to Cypress' implementation. This caused an infinite loop which would crash the browser. We've updated how we instrument XHR's to take this into account and deployed multiple fallbacks and strategies to prevent this kind of thing from happening in the future. Fixes [#166](../issues/166).

Misc:
- [`Cypress.Server.defaults({})`](https://on.cypress.io/api/api-server) now accepts a `urlMatchingOptions` option for passing options to [minimatch](https://github.com/isaacs/minimatch).
- [`cypress run`](https://github.com/cypress-io/cypress-cli#cypress-run-1) now exits with the number of test failures instead of always exiting with 0. This matches the same way [`cypress ci`](https://github.com/cypress-io/cypress-cli#cypress-ci-1) works. Fixes [#167](../.issues/167)
- In the [`cypress-cli`](https://github.com/cypress-io/cypress-cli) package version `0.11.1`, you can now pass the `--spec` option to [`cypress ci`](https://github.com/cypress-io/cypress-cli#cypress-ci-1). This enables you to run a specific spec file as opposed to all tests. Fixes [#161](../issues/161).


## 0.16.2 (06/11/2016)
Features:
- Added new [`cy.screenshot`](https://on.cypress.io/api/screenshot) command which can take screenshots on demand.
- When running headlessly or in CI Cypress will now automatically take a screenshot when a test fails. You can optionally turn this off by setting [`screenshotOnHeadlessFailure`](https://on.cypress.io/guides/configuration#section-global) to `false` in your [configuration](https://on.cypress.io/guides/configuration#section-global).
- Added new [`screenshotsFolder` configuration option](https://on.cypress.io/guides/configuration#section-folders) with default of `cypress/screenshots`.
- When running in [Circle CI](https://circleci.com/), we automatically export screenshots as artifacts which makes them available directly in their web UI. If you're using Circle CI, you'll be able to see screenshots without doing anything. If you're using [Travis CI](https://travis-ci.org/), you'll need to upload artifacts to an `s3 bucket`. This is a small slice of what is coming to help diagnose and understand errors in CI. Also in `0.17.0` we will automatically scroll the tests and more intelligently and open / close test commands so you can visually see what happened. Currently you may not see the test command's failure in the Command Log due to the view not scrolling.
- Added new [`cy.each`](https://on.cypress.io/api/each) command which iterates serially on a collection yielding the iteratee, the index, and the collection. Addresses [#156](../issues/156).
- [`cy.route`](https://on.cypress.io/api/route) can now accept a single function and/or you can pass a function to the `response` property. This allows you to lazily evaluate routing responses. Great for referencing [fixtures](https://on.cypress.io/guides/creating-fixtures). Addresses [#152](../issues/152).
- [`cy.contains`](https://on.cypress.io/api/contains) now accepts a regular expression. Addresses [#158](../issues/158).
- [`cy.type`](https://on.cypress.io/api/type) now accepts `{downarrow}` and `{uparrow}`. We do not move the caret but do fire all the proper events. Addresses [#157](../issues/157).

Bugfixes:
- [`cy.exec`](https://on.cypress.io/api/exec) now outputs additional `stderr` and `stdout` information. It additionally will automatically `source` your `$SHELL` which makes GUI apps behave as if they've been launched from your terminal. Fixes [#153](../issues/153) and fixes [#154](../issues/154).
- [`cy.then`](https://on.cypress.io/api/then) yielding nested subjects.
- [`cy.contains`](https://on.cypress.io/api/contains) no longer returns the last element found when siblings both contain the same content. Fixes [#158](../issues/158).
- Cypress no longer errors when you return a raw DOM element. It now correctly wraps this as the new subject.

Misc:
- [`cy.contains`](https://on.cypress.io/api/contains) now provides an even more specific error message when it was scoped to a particular DOM element and contained a selector. Fixes [#160](../issues/160).
- You will now see a very specific error message when we detect that you've mixed up `async` and `sync` code in a [`cy.then`](https://on.cypress.io/api/then) callback function. An example would be queuing up a new cypress command but then synchronously returning a different value.

## 0.16.1 (05/22/2016)
Features:
- [`Cypress.Cookies.debug()`](https://on.cypress.io/api/cookies#section-debug-usage) now works again. Additionally it provides much more feedback than it used to.
- [`Cypress.Cookies.debug(true, {verbose: false})`](https://on.cypress.io/api/cookies#section-turn-off-verbose-debugging-output) option has been added to remove verbose cookie object logging.

Bugfixes:
- Copy / Paste now works when logging in on OSX. Fixes [#145](../issues/145).
- Grammar: 'Login -> Log in'. Fixes [#146](../issues/146).
- Cypress now uses the body instead of headers to send external requests. Fixes [#148](../issues/148).
- When [`cy.then`](https://on.cypress.io/api/then) throws this no longer prevents the next test from issuing any commands. Fixes [#149](../issues/149).

Misc:
- Passing multiple arguments to [`cy.its`](https://on.cypress.io/api/its) now throws and suggests you use [`cy.invoke`](https://on.cypress.io/api/invoke). Fixes [#147](../issues/147).

## 0.16.0 (05/17/2016)
Notes:
- Updating through the Desktop App in **Linux** does not work. To update please run `cypress install` from the command line.
- We are still updating the docs to reflect all of these changes.
- All users must *LOG IN AGAIN* and re-add their projects. Sorry, we've changed the way we store local data.

Overview:
- `0.16.0` marks a significant change for Cypress. Before this we only issued commands using regular JavaScript and coordinated these with the backend server which is running. As of `0.16.0` we are now tapping into the underlying browser automation libraries which enable us to exceed the limitations of the JavaScript sandbox. This means we have total control over the browser for more powerful automation tooling. The downside is that we have only implemented these API's for Chrome, and therefore running on multiple browsers will no longer work. This is a temporary setback as we'll be adding driver support for all of the other browsers over a period of time. You can read more about our browser management [here](https://docs.cypress.io/docs/browser-management).

Breaking Changes:
- Running tests in Cypress now requires either Chrome, Chromium, or Canary to be installed on your OS environment. We intend to expand support for more browsers in the future, but for now, only these 3 are supported.
- Removed support for [`Cypress.Cookies.get`](https://on.cypress.io/api/cookies), [`Cypress.Cookies.set`](https://on.cypress.io/api/cookies) and [`Cypress.Cookies.remove`](https://on.cypress.io/api/cookies).
- Changed return of [`cy.getCookies`](https://on.cypress.io/api/getcookies) to return an array of cookies, each with properties include name, value, etc.
- Changed return of [`cy.clearCookies`](https://on.cypress.io/api/clearcookies) to return null (previously was returning Cookie that was cleared).
- [`Cypress.Cookies.debug`](https://on.cypress.io/api/cookies) has been temporarily disabled and will be re-enabled later.
- Browsers are spawned in a Cypress specific profile so that we can maintain a clean state apart of your regular browsing usage. You will notice that your extensions are no longer installed. This is on purpose. 3rd party extensions can often get in the way of Cypress and cause failures. However, developer specific extensions for Angular, Ember, and React do not cause any issues but you'll want to reinstall them. You only have to install them once and they will persist.
- The `whitelist` callback function of [`Cypress.Cookies.defaults`](https://on.cypress.io/api/cookies#section-defaults-usage) now receives a `cookie object` instead of just the `cookies name` as a string.

Features:
- When a project is initially run from the desktop app, you can now choose to run Cypress in a select number of browsers including: Chrome, Chromium, or Canary (depending on what's installed on your OS).
- Browser sessions are spawned independently of your existing profiles and we've disabled things like password saving / prompting, JavaScript popup blocking, and other features which get in the way of testing. Read more [here](https://docs.cypress.io/docs/browser-management)
- We automatically spawn Chrome in a **custom theme** so you can visually distinguish the difference between browser sessions spawned with Cypress vs your normal sessions. We know this may feel a little jarring because you're used to running Cypress alongside your other tabs. You will now see 2 chrome icons in your dock and you'll need to switch between them. We know this is problematic and confusing and we're looking into **changing the icon** of the Chrome running Cypress so it's easier to tell the Chrome sessions apart.
- Added new commands to handle getting, setting, and clearing cookies: [`cy.clearCookie`](https://on.cypress.io/api/clearcookie), [`cy.getCookie`](https://on.cypress.io/api/getcookie), and [`cy.setCookie`](https://on.cypress.io/api/setcookie).
- All the `cy.cookie` commands have been upgraded to take new options and can do much more powerful things outside of the JavaScript sandbox.
- Upgraded the Chromium version running headlessly and in CI from `47` to `49`.
- There is a new [`cy.exec`](https://on.cypress.io/api/exec) command that can execute any arbitrary system command. Additionally there is a new [`execTimeout` configurable option](https://on.cypress.io/guides/configuration#section-global) which is set to `60s` by default. Fixes [#126](../issues/126).
- There is a new [`numTestsKeptInMemory` configuration option](https://on.cypress.io/guides/configuration#section-global) that controls how many test's snapshots and command data is kept in memory while tests are running. Reducing this number will reduce the memory used in the browser while tests are running. Whatever this number is - is how many tests you can walk back in time when inspecting their snapshots and return values.  Addresses [#142](../issues/142).

Bugfixes:
- Cypress taskbar icon now displays correctly in OS X dark theme. Fixes [#132](../issues/132).
- Fixed issue where server error's stack traces were being truncated in the Desktop app rendering them impossible to debug. Fixes [#133](../issues/133).
- woff Fonts are now properly served from a local file system when using Cypress' web server. Fixes [#135](../issues/135).
- When an element's center is not visible the error message now includes the stringified element in question, and not `undefined`.
- Typing into an `input[type=tel]` now works. Fixes [#141](../issues/141).
- XHR's which have their `onload` handler replaced after `XHR#send` is called is now properly accounted for. Fixes [#143](../issues/143).

Misc:
- XHR requests for `.svg` files are no longer shown in the Command Log by default. Addresses [#131](../issues/131).
- Improved error when [`cy.request`](https://on.cypress.io/api/request) fails. The request parameters are now included in the error. Addresses [#134](../issues/134).
- When running a project in the new Cypress browser environment, if a new tab is opened, a message now displays discouraging the use of multiple tabs while testing. Addresses [#9](../issues/9).
- When navigating directly to `localhost:2020` outside of the new Cypress browser environment, a message now displays discouraging running tests outside of the new Cypress browser environment.
- If, for whatever reason, Cypress cannot communicate with the automation servers, your testing session will immediately end and you'll have the ability to re-spawn the browser.
- [`cy.fixture`](https://on.cypress.io/api/fixture) now has a default timeout of `responseTimeout` which is `20s`.
- [`cy.fixture`](https://on.cypress.io/api/fixture) can now properly time out and accepts an `options` argument that can override its default timeout.
- Improved initial Desktop Application startup performance by about `1.5s`.
- We now correctly store local data in each operating system's correct `Application Data` area. This will be more resilient to upgrades in the future.
- Running Cypress in a linux VM on VirtualBox no longer displays "black screens".
- Our internal proxy no longer strips `HttpOnly` cookie flags.
- Improved command errors and normalized many of them. Fixes [#137](../issues/137).
- JavaScript popup blocking is now disabled and will not interfere with running tests. Fixes [#125](../issues/125).
- We now capture synchronous errors from XHR `onreadystatechange` handlers.

## 0.15.4 (04/22/2016)
Notes:
- The docs have not yet been updated to reflect the changes to [`cy.its`](https://on.cypress.io/api/its) and [`cy.invoke`](https://on.cypress.io/api/invoke).

Breaking Changes:
- You can no longer improperly use [`cy.its`](https://on.cypress.io/api/its) and [`cy.invoke`](https://on.cypress.io/api/invoke). Using [`cy.invoke`](https://on.cypress.io/api/invoke) on a non function property will result in an error that tells you how to write it properly using [`cy.its`](https://on.cypress.io/api/its).

Features:
- Our [Gitter Chat channel](https://gitter.im/cypress-io/cypress) has now been directly integrated into Cypress's nav. Clicking on the `chat` icon will immediately display the current gitter chat log.
- Added a new link to Options dropdown in Desktop app for "Chat" that goes to our [Gitter Chat channel](https://gitter.im/cypress-io/cypress).
- [`cy.its`](https://on.cypress.io/api/its) and [`cy.invoke`](https://on.cypress.io/api/invoke) now support **dot separated** nested properties.
- Using [`cy.its`](https://on.cypress.io/api/its) on a function will now allow you to access its properties instead of automatically calling a function. Fixes [#122](../issues/122).
- Error messages and command messages for [`cy.its`](https://on.cypress.io/api/its) and [`cy.invoke`](https://on.cypress.io/api/invoke) have been improved.
- Adding an attribute called `data-cypress-ignore` to an element will prevent the internal Cypress proxy from rewriting any of its content or attributes.

Bugfixes:
- When running headlessly, windows created with `window.open` will no longer physically display. They are now correctly headless. Fixes [#123](../issues/123).
- The auto generated `example_spec.js` no longer errors on `cy.visit("app/index.html")` since that file would likely not locally exist.

Misc:
- Better error handling of unauthorized users attempting to login to Cypress with improved [Login documentation](https://on.cypress.io/guides/installing-and-running#section-logging-in).

## 0.15.3 (04/10/2016)
Features:
- Cypress will now [display the **resolved** configuration values when you open a project](https://on.cypress.io/configuration#section-resolved-configuration). This tells you the source of all config values.
- The latest version of the [Cypress CLI](https://github.com/cypress-io/cypress-cli) now accepts passing arguments to `cypress open`. Example: `cypress open --config waitForAnimations=false --env foo=bar,baz=quux`. This enables you to set and override local `cypress.json` configuration and additionally set environment variables.
- [Environment Variables](https://on.cypress.io/guides/environment-variables#section-overriding-configuration) that match any configuration keys (such as `pageLoadTimeout` or `watchForFileChanges`) now override their values. So, if you `export CYPRESS_WATCH_FOR_FILE_CHANGES=false` it will turn off this configuration option. Also note that we'll automatically normalize environment keys so: `CYPRESS_pageLoadTimeout=100000` and `CYPRESS_PAGE_LOAD_TIMEOUT=100000` will both be correctly handled. We'll also coerce values into `Boolean` or `Number` correctly.
- Cypress now correctly proxies `Websockets` that are pointed at the local Cypress server (typically `localhost:2020`). Because most users use [Socket.io](http://socket.io/), when Socket.io could not correctly connect over Websockets it would fall back to XHR polling. You may notice many less XHR requests in your command log (which is the intended behavior).
- The tray icon in OSX will now change colors. It will turn blue when you're running a Cypress project and red on any kind of failures such as syntax errors in `cypress.json`. It will turn back black when nothing is actively running.
- The title of your project is now the title of the browser tab (so you can easily tell Cypress tabs from one another).
- There is now a link to our [Gitter Chat](https://gitter.im/cypress-io/cypress) in the navigation of the web app.

Bugfixes:
- The `-s` or `--spec` option now works correctly. You now must pass a relative or absolute path to your spec file. This is much less confusing, allows you to easily autocomplete entries from bash, and will support `unitFolder` later when it's added. Assuming you want to run a spec file that is located in `cypress/integration/foo_spec.js` you would pass: `cypress run --spec cypress/integration/foo_spec.js`. Previously you could just pass `--spec foo_spec.js` which now no longer works (and was broken anyway). Fixes [#120](../issues/120).

Misc:
- Open sourced another core repo: [Cypress Core Desktop GUI](https://github.com/cypress-io/cypress-core-desktop-gui) which makes up the Cypress Desktop Application.
- Improved the [error message](https://github.com/cypress-io/cypress/issues/74#issuecomment-208422453) displayed to users on Windows attempting to download the Cypress Desktop app.

## 0.15.2 (04/03/2016)
Features:
- The [error message when Cypress detects that a test has ended early](https://on.cypress.io/guides/errors#section-the-test-has-finished-but-cypress-still-has-commands-in-its-queue) (there are still commands left in the queue) now displays a list of these commands with a much improved explanation.
- There is now a new [configuration option](https://on.cypress.io/guides/configuration): `watchForFileChanges` that, when set to `false` in the `cypress.json`, will prevent Cypress from attempting to watch for file changes and restart your tests.
- You can now set the default [`reporter`](https://on.cypress.io/guides/configuration) in `cypress.json` for use when running headlessly or in CI.

Bugfixes:
- The [`--reporter`](https://github.com/cypress-io/cypress-cli#cypress-run-1) CLI option is now working again.
- the `teamcity` reporter is now also working again.

Misc:
- Updated favicon + logo mark

## 0.15.1 (04/01/2016)
Features:
- [`cy.go`](https://on.cypress.io/api/go) and [`cy.reload`](https://on.cypress.io/api/reload) now accept a timeout option. Also, these commands would previously time out after the default `commandTimeout` of `4000ms`, but now they will timeout after `pageLoadTimeout` of `30000ms`.

BugFixes:
- When an integration test file is unable to run and the `integrationFolder` is not the default path, the UI error now properly prints the integration test file's path by stripping off `integration` in the path. Fixes [#117](../issues/117).
- [Cypress.Dom.isHidden()](https://on.cypress.io/api/dom#section-is-hidden-usage) will now throw error when it isn't passed a DOM element.

Misc:
- Renamed [configuration](https://on.cypress.io/guides/configuration) option `visitTimeout` to `pageLoadTimeout`. You don't need to change anything. If you were specifically setting `visitTimeout` in your `cypress.json` file it will be transparently rewritten `pageLoadTimeout` on the next server boot. This option was renamed because now multiple commands `cy.visit`, `cy.go`, and `cy.reload` all depend on this timeout option.
- The Cypress tray icon has been updated. It's much better now.

## 0.15.0 (03/28/2016)
Overview:
- As we get closer to a public release we've decided to focus on onboarding new users and new projects. We've made several breaking changes to help with this process.

Features:
- There is now an `example_spec.js` file that is scaffolded on new projects. This allows new users to instantly see Cypress successfully running on an example project and will answer many questions on writing your first tests. This `example_spec.js` file contains every single Cypress command and has approximately 70 tests.
- Added a welcome dialog for new projects that explains how Cypress scaffolds out it's folder structure. This dialog will only display if Cypress detects that you haven't written any tests or changed the initial `example_spec.js` file. The welcome dialog will no longer display after you've changed or added any tests.
- Added the ability to click on file/folder links from within the Cypress webapp that will spawn your OS file/folder finder and show you where the files are located in your project.
- There is now a default `cypress` folder that contains your test files, a `fixtures` folder with an example fixture, and a `support` folder with example support files. Inside `cypress` there is an `integration` folder that will contain your integration tests.
- You can now turn off `supportFolder` and `fixturesFolder` by passing `false` in `cypress.json`. This will automatically remove the folders the next time you open your project in Cypress. Fixes [#102](../issues/102).
- Restyled the tests list.

Breaking Changes:
- Cypress no longer looks at your `tests` directory for test files. Now, by default, it looks in the `cypress/integration` directory.
- We've removed the [configuration option](https://on.cypress.io/guides/configuration) `testFolder` and renamed it to `integrationFolder` inside of the `cypress.json`.
- We've renamed the `cypress` npm package to be [`cypress-cli`](https://github.com/cypress-io/cypress-cli). You'll see a giant deprecation warning until your scripts have been updated to reference `cypress-cli`. [More info here](https://www.npmjs.com/package/cypress). You can also uninstall the `cypress` npm package.
- Added new `fileServerFolder` [configuration option](https://on.cypress.io/guides/configuration) that can mount a directory other than your project root when using Cypress as a webserver.

Misc:
- Using [`cy.hover`](https://on.cypress.io/api/hover) will provide a detailed error message with a link for working around hover constraints. Addresses [#10](../issues/10)
- Internal routing errors in Cypress are now gracefully handled with `x-cypress-error` and `x-cypress-stack` set on response headers.
- Updated all of the repo names to be modular.

**What you need to do**:
- We did not write an automatic migration from `tests` -> `cypress`
- You need to manually move your existing test files from `tests` into `cypress/integration`.
- [Come into the gitter channel](https://gitter.im/cypress-io/cypress) and let us know if you have any problems or need help.

More Info:
- Why did you change the default test folder to be `cypress/integration`?
- We are adding support for unit testing in the near future and decided that there needs to be a separation between `unit` and `integration` tests. The actual runner will handle these two sets of specs very differently. It's important to make the change now so when we do add support for unit tests, you only have to create a `unit` folder inside of your `cypress` folder.

## 0.14.3 (03/20/2016)
Features:
- Added [`cy.getCookies`](https://on.cypress.io/api/getcookies) command for easy chain-ability. Fixes [#103](../issues/103).
- Cypress now outputs its version when passed the `--version` argument
- If you are not logged in on OSX, Cypress now issues a native system notification indicating to you that Cypress is running in your tray (many users often complained they could not tell Cypress was actually running)

Bugfixes:
- Handle clearing cookies better when they are created on a path other than `/`. Fixes [#104](../issues/104).
- Issuing Cypress Commands inside of a Promise now works. Fixes [#111](../issues/111).
- 'Add Project' dialog is no longer lost on blur. Fixes [#115](../issues/115).
- Desktop windows that are transparent no longer lose their box shadow.

Misc:
- `cy.visit` callback functions: `onBeforeLoad` and `onLoad` are now invoked with the current runnables context instead of with `cy`. This makes accessing properties in your tests much easier.



## 0.14.2 (03/14/2016)
Bugfixes:
- Chaining more cy commands after using `cy.wrap` now works. Fixes [#114](../issues/114).
- Cypress now handles events property when a DOM element is removed during a `cy.click` event. As per the spec, if `mousedown` causes element removal then `mouseup` and `click` and `focus` events will not be fired. Additionally if removal happens during `mouseup` then `click` event will not be fired. Also updated the `onConsole` groups to only display and indicate the events which actually fired. Fixes [#109](../issues/109).

Misc:
- Removed `fa-refresh` icons next to suites and tests until this behavior has been reimplemented due to ID removal.
- Removed resetting the runnable timeout when a `page load` event resolves. This prevents an edge case where the next test may show as timed out when running headlessly.

## 0.14.1 (03/13/2016)
Features:
- Project ID's and `cypress.json` are now only generated once you start your Cypress server. Previously they were created initially when you choose the project folder. This now means you won't have to cleanup excess files if you accidentally select the wrong folder. Additionally you can now use Cypress 100% offline. Previously the GUI would block until the project had an ID but this restriction has been lifted.

Bugfixes:
- The proxy server can now correctly proxy content on a `ipv6` host only. We had to patch node core to get this in, as by default node prefers `ipv4`. We now concurrently test all hosts via `dns.lookup` to find the first one that responds. This updated behavior now matches how other clients, like `curl`, and browsers resolve hosts. Fixes [#112](../issues/112).
- Simplified how Cypress stores projects and fixed some edge cases where Cypress would send an outdated Project ID.
- Prevent server from opening and immediately closing + re-opening when project is missing a Project ID and one is generated.
- Using Cypress as a file server and serving a file that's part of a folder that has a name containing a space now works. Fixes [#113](../issues/113).
- The existing `.cy` cache and settings are now correctly copied again after an app update.

Misc:
- Projects without an ID now error correctly when running in CI.
- When Cypress cannot proxy http content due to a software error it will attach a `x-cypress-error` and `x-cypress-stack` to the HTTP request for easy inspection and debugging.
- Cypress will now output its internal logger directly to the console when `CYPRESS_DEBUG` env var is set.
- Replaced Ruby / Compass with `node saas`.

## 0.14.0 (03/08/2016)
Summary:
- This update represents mostly a lot of internal structure changes. We swapped out the underlying Desktop architecture and refactored all of the backend code to prepare for an open-source release.
- If you choose to install Cypress from the [`CLI Tool`](https://github.com/cypress-io/cypress-cli) you must update to the latest version `0.9.1`. Just run `npm install -g cypress` and then you can run [`cypress install`](https://github.com/cypress-io/cypress-cli#cypress-install-1). You don't need to do anything if you update from within the Desktop GUI itself.

Features:
- The Desktop App has been re-skinned with misc GUI enhancements such as help text, popovers, clearer errors, better loading indicators, etc.
- The Desktop App's file size is now much smaller and unzips much faster. In the next release there will be a special `CI` build which removes the need to run `XVFB`.
- Test IDs have been removed. You will no longer see Cypress insert IDs into your test files. This was a feature we implemented on day 1 - the idea being we could track test performance and do regression analysis. Unfortunately, it will be a long time before we actually implement the data science to make this happen. For the time being, IDs presented unnecessary technical complexity and challenges with no real upside. We recommend you remove all of your existing IDs. We've added a new command to the CLI tool that can do this in one shot. [`cypress remove:ids`](https://github.com/cypress-io/cypress-cli#cypress-removeids-1) You may see IDs be reintroduced at a later time when we provide analytics.
- [`cy.then`](https://on.cypress.io/api/then) now supports a `timeout` option. Fixes [#110](../issues/110).
- All error messages from using the CLI have been rewritten and improved.
- Cypress will now automatically prompt you to add a project when using [`cypress run`](https://github.com/cypress-io/cypress-cli#cypress-run-1) on a project that has not yet been added.
- Domain cookies are now proxied better. There's still more work to do before they are 100% fixed but now most typical domain cookie scenarios should 'just work'.
- We've put together a new example repo called [`The Kitchen Sink`](https://github.com/cypress-io/examples-kitchen-sink). It demonstrates usage of every single Cypress command.

Bugfixes:
- Using [`cypress run`](https://github.com/cypress-io/cypress-cli#cypress-run-1) in OSX now works again.
- Added fs polling support to fix issues where Cypress would not detect file changes.
- Tests should reload inside of Cypress faster when they are changed.
- Better error messages when a command times out waiting for a promise to resolve. Fixes [#108](../issues/108).
- [`cy.viewport("ipad-2")`](https://on.cypress.io/api/viewport) now displays by default in portrait. Landscape orientation is now properly landscape. Fixes [#100](../issues/100).
- [`cy.click`](https://on.cypress.io/api/click) will now properly click within an element's bounding box when a `position` option is passed and the calculated coordinates are a fraction. This previously forced the click to happen outside of the element. Fixes [#99](../issues/99).
- `clientX` and `clientY` event properties are now correctly calculated for elements when the page is scrolled. Fixes [#98](../issues/98).
- [`cy.check`](https://on.cypress.io/api/check) and [`cy.uncheck`](https://on.cypress.io/api/uncheck) now correctly filter down the subject when a value is passed as an option. Fixes [#94](../issues/94).
- The desktop GUI will now display your email address when you have not set a name in GitHub.

Misc:
- Improved element display in Command Log when multiple elements are part of an assertion. Fixes [#96](../issues/96).
- [`cy.reload`](https://on.cypress.io/api/reload) now returns the window object of the newly reloaded page. Fixes [#105](../issues/105).

Known Issues:
- Clicking the 'reload' icon next to a test that does not have an ID will not work anymore. We're reworking this feature to work without the presence of IDs.

## 0.13.9 (01/28/2016)
Bugfixes:
- Prevent regression with not automatically scaling the viewport to fit into the window size

Misc:
- Update links to match new [documentation hub](https://docs.cypress.io)
- [`cy.debug`](https://on.cypress.io/api/debug) has been zipped up - it no longer logs confusing debugging information and now logs information about the previously run command.
- [`_`](https://on.cypress.io/api/cypress-underscore), [`$`](https://on.cypress.io/api/cypress-jquery), [`Promise`](https://on.cypress.io/api/cypress-promise), [`Blob`](https://on.cypress.io/api/cypress-blob), [`moment`](https://on.cypress.io/api/cypress-moment) utilities have been moved off of `cy` and are now attached to `Cypress`. This is much more consistent with how the `cy` and `Cypress` API's work. You can continue to use these objects off of `cy` but this has been deprecated and you will see a warning message.

## 0.13.8 (01/24/2016)
Features:
- Added [`cy.reload`](https://on.cypress.io/api/reload) command which does a full page refresh. This is the same as the user hitting the 'Reload' button. Additionally it matches the same argument signature as `window.location.reload`.

Bugfixes:
- Fixed situation where [`cy.viewport`](https://on.cypress.io/api/viewport) would not restore correctly between tests. Previously this would cause subsequent tests to be issued at the modified `cy.viewport`. Now viewport is automatically restored to the settings in your `cypress.json` file.

Misc:
- Using [`cy.its`](https://on.cypress.io/api/its) on a function or [`cy.invoke`](https://on.cypress.io/api/its) on a property now logs a deprecation warning. In the next major release this will become a full error. It is valuable to make a distinction whether you're operating on a property vs a function, and this change improves overall readability with less confusion.
- Cypress deprecations and warnings are now prefixed with: `Cypress Warning:` to indicate this message is coming from Cypress

## 0.13.7 (01/17/2016)
Bugfixes:
- Prevent error during element stringification on `<svg>`. Fixes [#93](../issues/93).
- Clarified on errors related to not being able to run in CI. Previously there was a "catch all" error indicating your Cypress API Key was invalid. This was oftentimes incorrect. More specific errors have been added.
- [`cy.type`](https://on.cypress.io/api/type) has been upgraded to handle current selection ranges. Previously if an `<input>` had a selection range as Cypress began to type, this would be ignored. Cypress now takes this into account and will type over any selected text (as native typing would do).

Misc:
- All Cypress related services have been updated to use `https`. We are forcing `https` redirects for everything except for `api.cypress.io`, which would be a breaking change. By the next minor release we will force that as well. Once we make this change we will remove all versions below `0.13.7`. So make sure you **are not** locking the Cypress version when running in CI. We periodically remove old Cypress versions which have security flaws and this is an example of one.

## 0.13.6 (01/09/2016)
Features:
- All commands now retry if the the associated element is disabled until the element is no longer disabled. If the command times out a specific error message is now thrown.
- [`cy.server`](https://on.cypress.io/api/server) and [`cy.route`](https://on.cypress.io/api/route) now take an optional `onAbort` callback which fires anytime an XHR is aborted

Bugfixes:
- Fixed edge case where XHR's which were already aborted were aborted a 2nd time when tests end. Cypress now only aborts currently running XHR's which have not already been aborted.
- When passing an array of aliases to [`cy.wait`](https://on.cypress.io/api/wait) there was an edge case where an incorrect error message was being thrown. The incorrect values were a combination of the wrong alias, the wrong timeout value, or the wrong request or response. Now Cypress correctly provides all 3 of these values.

## 0.13.5 (01/03/2016)
Features:
- Added new command: [`cy.go`](https://on.cypress.io/api/go) which accepts `back`, `forward`, or an arbitrary Number.
- [`cy.go`](https://on.cypress.io/api/go) enables you to navigate back or forward in your history. Cypress intelligently handles situations where moving forward or back causing a full page refresh, and will wait for the new page to load before resolving and moving onto new commands. It additionally handles situations where a page load was not caused (such as hash routing) and will resolve immediately.

Misc:
- Using `{force404: false}` will now output a warning explaining this is now the default option and can be removed safely.

## 0.13.4 (12/31/2015)
Features:
- Added `waitForAnimations` and `animationDistanceThreshold` [configuration options](https://on.cypress.io/guides/configuration)
- Cypress now automatically detects and waits for an element which is animating to stop animating. The threshold that Cypress considers *animating* is set to a distance of `5px` per `60fps`. In other words, if your element is moving too fast for a user to interact with, then Cypress considers the element animating and will wait until it finishes before attempting to interact with it. When we say 'interact' we mean apply command actions like [`cy.click`](https://on.cypress.io/api/click), [`cy.select`](https://on.cypress.io/api/select), [`cy.type`](https://on.cypress.io/api/type), [`cy.check`](https://on.cypress.io/api/check), etc. Waiting for animations prevents a series of edge cases and weird bugs where Cypress was interacting with elements **too** quickly which might cause undesired side effects in your application which are hard to track down. The downside to this implementation is that for every action Cypress must wait at least 2 run loops before applying actions. This slows down every action command by about `32ms`. If your app does not use animations you may wish to turn off this behavior in your `cypress.json` file.

Bugfixes:
- Prevent `undefined` error when attempting to [`cy.click`](https://on.cypress.io/api/click) an element which is fixed position when it is covered by another element. Cypress now correctly provides why it cannot click the element in question. Fixes [#90](../issues/90).
- Prevent infinite loop in edge cases when checking whether an element was hidden

Misc:
- The default behavior of [`cy.server`](https://on.cypress.io/api/server) has changed from `force404: true` to become `force404: false`. In other words, Cypress will no longer forcibly send XHR's to 404 status when these XHR's do not match any existing [`cy.routes`](https://on.cypress.io/api/). This change better aligns with predictable usage for most Cypress users.

## 0.13.3 (12/25/2015)
Notes:
- Merry Christmas everyone ;-)

Features:
- Overhauled the entire subsystem dealing with an element's visibility state. Previously we were simply using jQuery's `.is(":visible")` selector which was ineffective at truly determining when an element is "visible". Our changes now differ significantly from jQuery, but they match what a real user would consider visible, and the rules are fairly easy to explain. In other words these rules should just "make sense".
- An element is considered visible if it can be "interactive" with a user. In other words, if the user is able to click, type, drag, or otherwise physically interact with the element it is considered visible.
- Because of the additional complexities of how Cypress considers an element `visible`, we now have added the **exact** reason why an element is not visible when throwing an error. This means you'll see errors detailing whether an element or its parents have `display: none`, `visibility: hidden`, or whether an element is considered hidden because its effective `width` or `height` is zero. Whatever the reason, Cypress will indicate why your element is considered hidden.
- Exposed [`Cypress.Dom.isHidden`](https://on.cypress.io/api/dom) which holds the logic for determining an element's visibility. Modify this to change the rules.
- Upgraded [`cy.select`](https://on.cypress.io/api/select) to automatically retry when the `<select>` is disabled, its matching `<option>` is disabled, or when Cypress cannot find a matching `<option>`. This more correctly aligns with the behavior of other actions like [`cy.click`](https://on.cypress.io/api/click), which automatically retry until the element is ready to receive the action.

Bugfixes:
- Throw on [`cy.select`](https://on.cypress.io/api/select) when it cannot find a matching `<option>`. Also throw when `<select>` or a matching `<option>` is disabled. Fixes [#91](../issues/91).
- "Hidden" elements which actually displace height or width are now highlighted when restoring the DOM when a command is hovered.
- Margin on zero client width / client height is now displayed correctly on command hover and more accurately mimics the way Chrome Dev Tools highlights elements.
- Using `history.back`, `history.forward`, or `history.go` in CI or in headless mode now works again.

Misc:
- The updated hidden rules apply to all assertions like `should("be.hidden")`, and how Cypress indicates an element is hidden displays in the Command Log.
- Updated many error messages to be more explanatory and precise.
- Elements which are stringified during errors now indicate their text content (truncated to 10 characters) `<button>Save</button>` or whether they contain children elements by indicating an ellipsis `<div>...</div>`.
- The [`Routes` instrument panel](https://on.cypress.io/api/routes) now displays the column: `Stubbed` instead of `Status`, which indicates whether a route is stubbing matching XHR's.

## 0.13.2 (12/20/2015)
Notes:
- Docs have been updated for [cy.wait](https://on.cypress.io/api/wait), [cy.route](https://on.cypress.io/api/route), [cy.server](https://on.cypress.io/api/server), and [deprecations](https://on.cypress.io/guides/deprecations) to reflect these changes.

Features:
- Added `responseTimeout` [configuration](https://on.cypress.io/guides/configuration) value.
- [`cy.wait`]https://on.cypress.io/api/wait) has been upgraded to now use two separate `timeout` values. In previous versions [`cy.wait`](https://on.cypress.io/api/wait) used the `commandTimeout` and would automatically time out if the XHR did not achieve a response in that time frame. Now [`cy.wait`](https://on.cypress.io/api/wait) will go through two independent timeout phases. At first [`cy.wait`](https://on.cypress.io/api/wait) will wait for an XHR to be requested which matches its route. It will wait up to the value configured with `requestTimeout` (default 5000ms). After it sees a matching request it will then go into `response` waiting mode. It will wait up to the value configured with `responseTimeout` (default 20000ms). When [`cy.wait`](https://on.cypress.io/api/wait) fails you now receive a much better error message indicating exactly which phase failed. Whether a request was never sent out, or whether it timed out waiting for a response. This gives you the best of both worlds and prevents situations where Cypress was timing out on slow servers. By creating new configuration values: `requestTimeout` and `responseTimeout` you can now directly control this behavior without affecting other regular commands.

Bugfixes:
- Prevent removing trailing new lines on fixtures after formatting
- Added cache buster to test files which forces them to be reloaded in the `Sources` panel after making modifications. In previous versions when test files were live reloaded Chrome would not display their new contents due to a bug in Dev Tools. We've now worked around this issue.

Misc:
- Removed `{stub: false}` option from [`cy.server()`](https://on.cypress.io/api/server) and [`cy.route()`](https://on.cypress.io/api/route). Cypress will now log a deprecation warning when you use the this option. Removing this option helps simplify the API because now Cypress can figure out whether you really want to stub the route based on whether you've provided a response or not. If you have not provided a response, the default behavior will be to not stub. If you do provide a response, Cypress will stub the route.
- Repurposed `requestTimeout` to now mean the time we wait for an XHR to be requested. Changed [`cy.request`](https://on.cypress.io/api/request) to now use `responseTimeout` configuration value.
- Updated many error messages to be more consistent.
- Added special error messages when elements can not have actions applied to them with a suggestion to use `{force: true}`.

## 0.13.1 (12/11/2015)
Notes:
- We are aware of issues running in CI with Linux builds, and are working through those issues.

Bugfixes:
- Prevent headless / CI from throwing errors on `history.pushState` and `history.replaceState`.
- Prevent edge case where `aliasing` in the command log was aliasing the wrong command
- Prevent XHR's from throwing errors on `arraybuffer` content. Properly set `xhr.responseBody` for `XML`, `blob`, and `arraybuffer`.
- Headless running is now fixed in OSX. This was due to a bug with app signing + unzipping via the CLI.

## 0.13.0 (12/9/2015)
Summary:
- Though it may not look like much, this upgrade was a long time in the making. There were limitations in the way we were currently handling headless / CI builds which restricted our ability to make updates or fix bugs. Additionally CI runs would randomly crash for no good reason. We decided to split out the headless / CI process into it's own independent Chromium application which is now independently controlled, and is much more reliable. This upgrade enables us to handle CI features coming down the pipe and was necessary for moving forward.

Features:
- Upgraded `Chromium` for headless and CI runs from `41` to `45`
- You will now see better stack traces and errors when running headlessly / in CI. No more `undefined is not a function` errors.
- Ported all links to use the new Cypress CDN
- [Documentation + updates for the CLI tool](https://github.com/cypress-io/cypress-cli)

Bugfixes:
- New chromium upgrade prevents synchronous XHR freezes
- New chromium upgrade fixes situation where extremely long CI runs would sometimes randomly crash
- Fixed problem with rewriting content on elements which contained `<svg>` elements

Breaking changes:
- Temporarily ignoring the `--reporter` option for headless / CI runs. Currently it is locked to the `spec` reporter, which is the default. This will be fixed in the next few patch releases.
- ~~Accessing `window.history.go()`, `window.history.back()`, `window.history.forward()` will throw an error when running headlessly / CI. This is a regression that will be fixed - hopefully very soon.~~ This is fixed in [`0.13.3`](https://github.com/cypress-io/cypress/wiki/changelog#0133-12252015)
- While this new Chromium application passes our internal tests, it may crop up other regressions we aren't aware of. If you're experiencing different behavior in CI vs running locally in Chrome, this may be an indication of these.

## 0.12

[0.12 Changelog](0.12 Changelog)

## 0.11

[0.11 Changelog](0.11 Changelog)

## 0.10

[0.10 Changelog](0.10 Changelog)

## 0.09

[0.09 Changelog](0.09 Changelog)

## 0.08

[0.08 Changelog](0.08 Changelog)

## 0.07

[0.07 Changelog](0.07 Changelog)

## 0.06

[0.06 Changelog](0.06 Changelog)

## 0.05

[0.05 Changelog](0.05 Changelog)

## 0.04

[0.04 Changelog](0.04 Changelog)

## 0.03

[0.03 Changelog](0.03 Changelog)
