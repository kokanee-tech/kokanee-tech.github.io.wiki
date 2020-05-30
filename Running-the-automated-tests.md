The automated tests in this project are mostly unit tests.
Each unit test covers a small section of the code to ensure that it behaves individually as intended.
Unit tests do not cover all possible interactions between components, hence why manual testing is needed.

### Running Automated Tests in the Browser
In this project, the automated tests are run when the page loads
and the results are written to the browser console.
To view the browser console, open the developer tools and select the Console tab.
This may vary depending on which browser you are using.
To open developer tools for Chrome on macOS, press `Option-Command-I`.
(Unfortunately, accessing the browser console on a mobile device is not straightforward).

### Running Automated Tests from the Command Line
If you have cloned the repo, you can also run the automated tests from the command line
using `npm run test`.
