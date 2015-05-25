
There may be cases where you want to call the approval helper without it being part of a testing framework. In this scenario you can directly call the `verify` method and give it information about where to save the approved file and data to be approved.

```JavaScript
var approvals = require('approvals');

approvals.verify(
    dirName,      // Directory to place the approved.txt file
    testName,     // name of the tests (used to generate the 'testName.approved.txt' file name
    data,         // string of data that we will be approving
    config        // Optional: override any configuration defined in https://github.com/approvals/Approvals.NodeJS#config-overriding EX: array of reporters ["gitdiff", "p4merge"]
)
```

## Example:

1. Install approvals `npm install approvals`
2. Save the below sample to file `sample.js`

  ```
  var approvals = require('approvals');
  var data = "Hello World";
  approvals.verify(__dirname, 'helloWorldTest', data);
  ```
3. run the sample `node sample.js`