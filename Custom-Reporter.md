
# What is a Reporter?

When a verification fails (or when your `*.received.txt` file does not exactly equal the `*.approved.txt`) we throw an exception within the test to fail the test. But before we throw the exception we call `report(...)` on a reporter.

Examples of some reporters:

- gitdiff (runs a diff of the approved/received through `git diff`)
- opendiff (compares approved/received files in p4merge)
- donothing (does nothing :))

#What if I want a custom diff reporter?

## How do I create a custom diff reporter?

A custom diff reporter is an object that has two methods `canReportOn` and `report`. Below is an example of a simple custom diff reporter.

```javascript

var MyCustomReporter = function () {
	return {
		name: "MyCustomReporter",
		canReportOn: function(file){
			// Maybe here you check that you can handle the file extension of the file.
			// or open up the file and do something more complicated to determine if you're
			// reporter can handle the file being passed in.
			return true;
		},
		report: function(approved, received){
			// Do you custom report work here. 
			// param: approved = the full file path to the approved file
			// param: received = the full file path to the received file
		}
	};
};

```

Given the above reporter, there are now 2 ways to use it.

1. In a specific test scenario like
    ```javascript
    require('approvals').mocha(__dirname);

    describe('When running some tests', function () {
        it('should be able to use Approvals', function () {
            var data = "Hello World!";
            this.verify(data, new MyCustomReporter());
        });
    });
    ```

2. Configure it globally

    ```javascript
    require('approvals').configure({
        reporters: [ new MyCustomReporter(), 'gitdiff', 'opendiff' ]
    }).mocha(__dirname);
    
    describe('When running some tests', function () {
        it('should be able to use Approvals', function () {
            var data = "Hello World!";
            this.verify(data);
        });
    });
    ```

