## Building ControlsFX ##

ControlsFX library consists of several projects, which can all be built at once or separately.

- Building the whole project: execute ***gradle clean build*** in the root of the project
- Each specific project can be built by executing the same command in its respective root
- Building  `controlsfx-samples` requires cached dependency to `controlsfx` artifact. In order to see your changes in `controlsfx` show up in `controlsfx-samples`, run ***gradle clean install*** on `controlsfx`
- To execute `controlsfx-samples` from command line use ***gradle run***  inside `controlsfx-samples` subproject

---
## Importing into IDE ##

### Eclipse ###

1. Make sure Gradle IDE is installed  
1. Choose  `File > Import`
1. In the following Ipport dialog choose `Gradle Project`
1. Set root folder to point to your`ControlsFx` local repository
1. Press `Build Model` button to generate Gradle model
1. In the project list select projects you'd like to import
1. Choose desired Gradle options below.
1. Press `Finish` button. 


### Idea ###
1. Make sure Gradle tooling is installed
1. In Module Settings window select `Import module`
1. In following window select `build.gradle` file in the root of your local `ControlsFX` repo
1. Press `Finish` button


### Netbeans ###
1. Make sure Gradle Support is installed
1. Choose `File > Open Project` and select `ControlsFX` root directory
1. Press `Open Project` button