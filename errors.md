## Errors
- [Sorry, there's something wrong with this file](#sorry-theres-something-wrong-with-this-file)

## Sorry, there's something wrong with this file

![screen shot 2015-12-01 at 12 23 31 pm](https://cloud.githubusercontent.com/assets/1268976/11508365/6a0d61d6-9826-11e5-89f8-4c4ddf1e7cbf.png)

This message means that Cypress was unable to read or find any tests in the specified file.

You'll typically receive this message due to:

- JavasScript syntax errors which prevent Cypress from reading your tests
- Compilation errors from typos in `.coffee` files

Check your Dev Tools Console for JavaScript errors or warnings. If Cypress failed to compile a `.coffee` file, you will see the network request have a `500` status code in the Network tab.

You'll also get this message if you've just created an empty file, and have not yet written any tests.

*TODO: we should not display this message if the file is empty, and instead provide a more accurate error message*