Approvals integration for the [Mocha test runner](http://visionmedia.github.com/mocha/)

## Quick start.
```javascript
require('Approvals').mocha(__dirname);

describe('With a Mocha describe', function () {
	describe('And a Mocha sub-describe', function () {
		it('should be able to use Approvals', function () {

			var data = "Hello World!";

			// Call the Approvals verify with some data.
 			this.verify(data);
		});
	});
});
```

## Same as above with some comments.
```javascript
// What's the purpose of this?
// We're invoking a mocha BeforeEach(...) and adding an approvals
// 'verify' method to the 'this' object used in the test below.
require('Approvals').mocha(__dirname);

describe('With a Mocha describe', function () {
	describe('And a Mocha sub-describe', function () {
		it('should be able to use Approvals', function () {

			var data = "Hello World!";

			// Now you can call the 'verify' function we 
			// attached to the 'this' object in the require above.
 			this.verify(data);
		});
	});
});
```

### Happy Testing!