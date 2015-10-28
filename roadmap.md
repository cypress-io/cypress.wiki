## Roadmap

#### Typing
- typing into `cy.document`
- key combinations (useful for testing shortcuts)
- `cy.tab` command
- typing into native `date`, `datetime`, `datetime-local`, `time`, `month`, `year` inputs

#### ~~Viewport~~ (DONE)
- ~~cy.viewport command to resize the viewport~~
- ~~auto scaling viewports to fit~~
- ~~viewport shortcuts for common mobile resolutions~~
- ~~default viewport size~~
- ~~displaying dynamic width/height/scale values~~

#### Scrolling
- misc improvements to scrolling logic
- prevent always scrolling element to the top
- handle issues where body cannot be scrolled

#### Settings
- settings UI page for modifying all `cypress.json` values

#### Redesign
- new `/organize` specs list page
- new `/tests/{id}` test runner page
- recently opened tests
- search + autocomplete tests

#### ~~CI~~ (DONE)
- ~~headlessly run Cypress~~
- ~~run all tests~~
- ~~support for TravisCI~~

#### ~~Examples~~ (DONE)
- ~~document TodoMVC tests~~
- ~~show examples working in CI~~
- ~~animated gifs showing usage~~

#### Unit Testing
- plugin / hooks
- preprocessing specs
- configuration options
- requirejs / browserify / webpack / etc

#### XHR's
- automatically wait for XHR requests
- ~~XHR assertions without mocking~~
- ~~logging all XHR's, not just mocks~~
- `window.fetch` support
- ~~enable XHR's to leave browser for debugging~~