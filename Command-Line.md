I've always wanted the ability to step up a command line output and run an approval test (without dropping down into a testing framework or the usual coding places (node, C#, etc). Now you can run approvals with a simple commandline utility.

# Install

`npm install -g approvals`



# Usage

approvals testName
        [--forceapproveall]   : Skip the approve step and apply the results to the .approved.txt file (good for a first time run)
        [--reporter difftool] : supports multiple EX: --reporter opendiff --reporter gitdiff
        [--outdir]            : dir to place approval file - defaults to current directory
        [--verbose]           : extra debug info
        TODO:                 : We need to extend the supported args to include other approval options. (file an [issue](https://github.com/approvals/Approvals.NodeJS/issues) if you need one that's not here)

# Examples

## Simple hello world

    echo 'Hello World!' | approvals helloWorldTest

## Specify diff reporter (great for C.I.)

    echo 'Hello World!' | approvals helloWorldTest --reporter gitdiff

## Multiple diff reporters

    echo 'Hello World!' | approvals helloWorldTest --reporter gitdiff --reporter p4merge


Missing parameter: stupply a test name ex: echo "hello" | approvals myFirstTest. This will become the file name myFirstTest.approved.txt in the current directory
