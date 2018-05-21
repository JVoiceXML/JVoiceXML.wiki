# Environment / Prerequisites
The project must be built on a Windows environment due to the Kinect Implementation modules' dependency on MSBuild and the Kinect for Windows SDK.

The following prerequisites must be installed
* JDK (minimum version unknown. Tested with JDK 8)
* [MS Visual Studio Express 2015](https://www.visualstudio.com/vs/visual-studio-express/). Run the installer and select default components plus Tools and Windows SDKs.
* [Kinect for Windows SDK](https://www.microsoft.com/en-us/download/details.aspx?id=40278)

Note that the build fails against MS Visual Studio Community Edition 2017.

Gradle is optional. If gradle is not installed use the provided `gradlew` wrapper to run the build. 

# How to build
Run `gradle assemble` (or `gradlew assemble` to use the wrapper if Gradle is not installed). 

Note that `gradle build` does not currently work due to failing tests in some submodules.
