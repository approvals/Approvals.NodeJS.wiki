I've always wanted the ability to step up a command line output and run an approval test (without dropping down into a testing framework or the usual coding places (node, C#, etc). Now you can run approvals with a simple commandline utility.

# Install

`npm install -g approvals`


# Usage

Usage: approvals testName

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **[--reporter difftool]** : supports multiple EX: `--reporter opendiff --reporter gitdiff`

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **[--outdir]**            : dir to place approval file - defaults to current directory

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **[--verbose]**           : extra debug info

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;  **TODO:**                 : We need to extend the supported args to include other approval options. (file an [issue](https://github.com/approvals/Approvals.NodeJS/issues) if you need one that's not here)

# Examples

    echo 'Hello World!' | approvals helloWorldTest --reporter gitdiff
