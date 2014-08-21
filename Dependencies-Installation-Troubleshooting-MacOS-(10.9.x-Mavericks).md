This is a troubleshooting page for those who are having difficulties installing dependencies based on the [[Dependencies Installation MacOS]] guide specifically targeted to users with a clean install of MacOS 10.9.x Mavericks. 

These troubleshooting notes are based our tests with a clean installation of MacOS 10.9.4 Mavericks. 

## Issues

Following all the steps listed in [[Dependencies Installation MacOS]] work great, until you try to `pip install pyobjc-core`. This step and the following `pip install pyobjc` will fail because the `pyobjc-core` installer appears to be calling `xcodebuild` within a subprocess. 

Prior to Mavericks, it seems that calling `xcodebuild` would have redirected/linked to the command line tools compiler. However, this is no longer the case and unfortunately XCode needs to be installed. This issue is documented on [stackoverflow](http://stackoverflow.com/questions/19605862/unable-to-use-xcodebuild-on-mavericks-with-command-line-tools-installed)    

## Solution 

Ideally we want to find a clean way to install `pyobjc` without installing the massive XCode application, but at current it does not seem possible. We have raised this issue with the `pyobjc` community [here]( https://bitbucket.org/ronaldoussoren/pyobjc/issue/89/error-when-installing-pyobjc-251-on-os-x) 

+ Install XCode
+ `pip install pyobjc-core`
+ `pip install pyobjc-framework-QTKit` 

It is not necessary to install all of `pyobjc` in order to run Pupil Capture and Pupil Player. Additionally, at time of writing, `pip install pyobjc` will likely fail because there is no compatible GameKit framework for `pyobjc` version 3.0.1. This is a known issue, and it seems that the `pyobjc` community is aware of it and working on a solution. See issue [here](https://bitbucket.org/ronaldoussoren/pyobjc/issue/92/failed-to-install-pyobjc-301-with-pip-on)