> NOTE: we removed jasmine integration with approvals `v2.0.0` due to lack of knowledge to integrate... We'd love to support it, but need some help there...

Approvals integration for the [Jasmine test runner](http://pivotal.github.io/jasmine/)


## Quick start.

```javascript
require('Approvals').jasmine(__dirname);

describe('With a Jasmine describe', function () {
	it('should be able to use Approvals', function () {

		var data = "Hello World!";

		// Call the Approvals verify with some data.
		this.verify(data);
	});
});
```

## Same as above with some comments.

```javascript
// What's the purpose of this?
// We're invoking a jasmine BeforeEach(...) and adding an approvals
// 'verify' method to the 'this' object used in the test below.
require('Approvals').jasmine(__dirname);

describe('With a Jasmine describe', function () {
	it('should be able to use Approvals', function () {

		var data = "Hello World!";

		// Now you can call the 'verify' function we 
		// attached to the 'this' object in the require above.
		this.verify(data);
	});
});
```

### Happy Testing!