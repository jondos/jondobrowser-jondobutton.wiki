## Development  
Currently this repository has only master branch.  
When a new version of torbutton is released, there are 2 ways to update this repository.  
You can compare the last 2 versions of torbutton and manually make that changes to this master branch.  
Or you can merge the torbutton's master branch to this repository's master branch and create a new workspace branch to work and apply patch.  
## Before deploying  
After patch, **PLEASE TAG IT** so that it can be used in jondobrowser-build.  
Currently, jondobrowser-build uses "1.9.7.4jondo2" tag to build JonDoBrowser, because Torbrowser uses Torbutton-1.9.7.4.  
This version may change in future releases, so keep in mind that tagname should also change according to this version.  
For example, if Torbrowser 8.0 uses Torbutton 2.0.0.0, then changes should be tagged as 2.0.0.0jondo*. Here * denotes the version number (starting from 0) of the jondo-related changes.  
This version can be obtained in torbutton's [config](https://gitweb.torproject.org/builders/tor-browser-build.git/tree/projects/torbutton/config) file.  
For more information on updating this repository, please refer to this [wiki page](https://github.com/jondos/jondobrowser-build/wiki/How-to-tag-and-sign-a-commit).  
## Deploying  
If you want to test the changes quickly, you don't need to go through tag and build.  
Just zip the files and directories inside `src` directory. (Don't use .tar.gz)  
And change its filename to `info@jondos.de.xpi`.  
Now copy this file into the following directories in local JonDoBrowser.  
For Windows and Linux,  
`[JonDoBrowser installation directory]/Browser/JonDo/`  
`[JonDoBrowser installation directory]/Browser/JonDoBrowser/Data/Browser/profile.default/extensions/`  
For OSX,  
`[JonDoBrowser app bundle directory]/Contents/MacOS/JonDo/`  
`[JonDoBrowser app bundle directory]/Contents/Resources/distribution/extensions/`  
