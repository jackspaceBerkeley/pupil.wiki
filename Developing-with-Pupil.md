<img align="left" height="150" src="media/icons/Pupil_Logo_wiki-05.png"> 
<br>
<br>
This page will serve as a guide for developers and will contain high level overview of code and organizational structure. If you want to develop a plugin or to extend Pupil for your needs, this is the place to start.  This page will not host detailed documentation of code.  We're working on code documentation, and when it's done we will put code documentation online at read the docs 

## Github
### Branching Conventions
We make changes almost daily and sometimes features will be temporarily broken in some development branches.  However, we try to keep the `master` branch as stable as possible and use other branches for feature development and experiments. Here's a breakdown of conventions we try to follow.
* `tags` - when we've finished making a new feature, or refactored code, we make a tag following the [semantic versioning][semver] protocol.  Check out the [releases][releases]. 
* `master` - this branch tries to be as stable as possible - incremental and tested features will be merged into the master.  Check out the [master branch][master-branch].  
* `branches` - branches are named after features that are being developed. These branches are experimental and what could be called 'bleeding edge.'  This means features in these branches may not be fully functional, broken, or really cool... You're certainly welcome to check them out and improve on the work!   

### Pull Requests

### Issues


[semver]: http://semver.org/
[releases]: http://github.com/pupil-labs/pupil/releases
[master-branch]: https://github.com/pupil-labs/pupil/tree/master