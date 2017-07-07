## 0.20.0 (Upcoming)
Features:
- [x] [`cy.trigger` command](../issues/406)
- [x] [`cy.scrollTo` command](../issues/497)
- [x] [`cy.scrollIntoView` command](../issues/498)
- [x] [Update cy.click() command to accept more position arguments](../issues/499)
- [x] [Add support to cy.type() for inputs of type date, time, month, week](../issues/27)
- [x] [Update `Cypress._` to use lodash instead of Underscore](../issues/548)
- [ ] [Refactor custom command rules, remove undocumented `cy.chain`](../issues/465)

Bugfixes:
- [ ] [When editing cypress.json file, dead Chrome page is shown](../issues/492)
- [x] If any of an element's parent's overflow is ‘hidden’, we now calculate if
the element is outside of the boundaries of that parent element and validate visibility assertions accordingly. Fixes [#410](../issues/410)
- [x] [Fix issues with cy.type() appending text](../issues/503)
- [x] [Fix issue with cy.type() and email inputs](../issues/504)
- [x] [Fix issue with cy.clear() and number inputs](../issues/490)
- [ ] [Improve browser detection](../issues/511)
- [x] [cy.exec() fails when running Cypress in docker](../issues/517)
- [x] [Cypress CLI no longer requires git to install](../issues/124)

Misc:
- [x] When element's are not visible due to being covered by another element, the error message now says what element is covering the element.
- [x] Update Cypress jQuery version from 2.1.4 to 2.2.4 
- [x] [`cy.select()` Should Look For Trimmed Value Inside of `<option></option>`](..issues/175)
- [ ] Convert zip -> tar.gz
- [ ] NPM Module versioning
- [ ] Remove `npm install -g cypress-cli`
- [ ] [Support per-project `state.json`](../issues/512)
- [ ] [Change Desktop GUI update banner with messaging about package.json versioning](../issues/513)
- [ ] [Cypress GUI needs to be updated to account for cypress being installed per project as npm module](../issues/500)
- [ ] [Throw when a value other than `cy` is returned from a test or command function](https://github.com/cypress-io/cypress/issues/463)
- [ ] [returning a promise in a custom command should throw](https://github.com/cypress-io/cypress/issues/435)
- [ ] Addressing [Resolve data in custom command](https://github.com/cypress-io/cypress/issues/198)

## Previous Releases

- For previous releases, please see our [Changelog](https://on.cypress.io/changelog)