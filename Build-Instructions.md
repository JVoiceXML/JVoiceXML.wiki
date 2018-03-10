# Environment / Prerequisites
The project must be built on a Windows environment due to the Kinect Implementation modules' dependency on MSBuild and the Kinect for Windows SDK.

The following prerequisites must be installed
* JDK (minimum version unknown. Tested with JDK 8)
* [MS Visual Studio Express 2015](https://www.visualstudio.com/vs/visual-studio-express/). Run the installer and select default components plus Tools and Windows SDKs.
* [Kinect for Windows SDK](https://www.microsoft.com/en-us/download/details.aspx?id=40278)

Note that the build fails against MS Visual Studio Community Edition 2017.

Gradle is optional. If gradle is not installed use the provided `gradlew` wrapper to run the build. 

# How to build
Run `gradle build` (or `gradlew build` to use the wrapper if Gradle is not installed). The build will fail on the first run with error: 

`KinectRecognizer.cpp(24): fatal error C1083: Cannot open include file: 'org_jvoicexml_implementation_kinect_KinectRecognizer.h'`

To resolve this, copy the `org_jvoicexml_implementation_kinect_KinectRecognizer.h` file from org.jvoicexml.implementation.kinect\build\include to org.jvoicexml.implementation.kinect\src\main\cpp. Then run the build command again.

On this second attempt, all components should build but the build will fail due to failing tests.

* TODO: Fix missing header file in build
* TODO: Fix failing tests
