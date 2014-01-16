We make changes almost daily and sometimes features will be temporarily broken in some development branches.  However, we try to keep the `master` branch stable and use other branches for feature development. Here's a breakdown of how we use branches
* `tags` - when we've finished making a new feature, or refactored code, we release a tag following the [semantic versioning][semver] protocol 
* `master` - this branch tries to be as stable as possible - incremental and tested features will be merged into the master. 
* branches - branches are named after features that are being developed.  These are experimental and 'bleeding edge.'  This means features in these branches may not be fully functional/broken, or really cool... You're certainly welcome to check them out and improve on the work!   

[semver]: http://semver.org/