Welcome to the Approvals.NodeJS wiki!

## Test Frameworks
- [[Mocha]]
- [[Jasmine]]

## Diff Tools
- git diff (console diff)
- p4merge
- tortise merge
- beyond compare
- opendiff
- Visual Studio Diff tool (Windows only)

## Customizations

- [[Custom Reporter]]

## Other Options

### Force Approve All

If you use mocha or jasmine and pass the `--forceverifyall` command it will automatically take the `*.received.txt` file and save it to the `*.approved.txt` file. This is useful for when you have lot of files to approve, and you are confident that the change is going to be correct across all. (DANGER: this doesn't guarantee that the change is correct - just gives you a tool to reduce friction when you need it)