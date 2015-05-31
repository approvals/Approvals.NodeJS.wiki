Welcome to the Approvals.NodeJS wiki!

## Test Frameworks
- [[Mocha]]
- [[Jasmine]]
- [[Manual API]]

## Supported Diff Tools

| Program        | Windows           | Mac/Linux  | Notes |
| ------------- |:-------------:|:-----:| ------ |
| [Beyond Compare](http://www.scootersoftware.com/) | &#10003; | &#10003; | |
| [git diff](http://git-scm.com/docs/git-diff) (console diff) | &#10003; | &#10003; | Great for C.I. builds runs. |
| [nodediff](https://github.com/kpdecker/jsdiff) (console diff) | &#10003; | &#10003; | colorized CLI output without a popup of a diff tool |
| [opendiff](https://developer.apple.com/library/mac/documentation/Darwin/Reference/ManPages/man1/opendiff.1.html) |  | &#10003; | |
| [p4merge](http://www.perforce.com/product/components/perforce-visual-merge-and-diff-tools) | &#10003; | &#10003; | |
| [Tortise merge](http://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-dug-merge.html) | &#10003; | &#10003; | |
| [Visual Studio Diff tool](http://msdn.microsoft.com/en-us/library/bb385990.aspx) | &#10003; |  |

## Customizations

- [[Custom Reporter]]

## Other Options

### Force Approve All

If you use mocha or jasmine and pass the `--forceapproveall` or `-f` command it will automatically take the `*.received.txt` file and save it to the `*.approved.txt` file. This is useful for when you have lot of files to approve, and you are confident that the change is going to be correct across all. (DANGER: this doesn't guarantee that the change is correct - just gives you a tool to reduce friction when you need it)