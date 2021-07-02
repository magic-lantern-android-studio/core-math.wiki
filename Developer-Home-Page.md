This page provides information on developing the Magic Lantern Android Studio **mlmath.jar** library.

# Table of Contents

* [Build Core Math Utility Library](#build-core-math-utility-library)
  * [Export Jars](#export-jars)
    * [Export Sources Jar](#export-sources-jar)
  * [Stage Jars](#stage-jars)
* [Unit Testing](#unit-testing)

## Build Core Math Utility Library

To build the Magic Lantern Core Math library, ***mlmath.jar***, open the existing Android Studio project found at **"~/MagicLantern/core-math"**. In the Android Studio launch screen, select **"Open an existing Android Studio project"**. In the **"Open File or Project"** dialog panel, navigate to *"~/MagicLantern/core-math"* directory and select **"OK"**. This will bring up the main Android Studio IDE, showing the *"core-math"* project in the **"Project"** window (you may need to expand this Window to see the project). By default, the project should successfully build.

> Note: You may need to install the build tools and sync the project before the build is successful. The **"Messages Gradle Sync"** window will display an Error if this is the case.

### Export Jars

Export the jar by running the **"exportJar"** Gradle task. To do this, open the **"Gradle"** window and navigate to the **"core-math->app->Tasks->other"** folder. There you should see an *"exportJar"* task; run the task by selecting it (double-click). The *mlmath.jar* library will be created in the project's *"app/release"* directory.

#### Export Sources Jar

The source files may also be exported to a jar by running the **"exportSourcesJar"** Gradle task. To do this, open the **"Gradle"** window and navigate to the **"core-math->app->Tasks->other"** folder. There you should see an **"exportSourcesJar"** task; run the task by selecting it (double-click). The *mlmath-sources.jar* library will be created in the project's *"app/release"* directory.

### Stage Jars

Copy the *mlmath.jar* library to the other Magic Lantern projects that are dependent upon it. This can be done by running the ***"~/MagicLantern/mle-tools/scripts/stagelibs.py"*** python script. Pass in the name of the project, **core-math**, to copy the jar library:

~~~
$ cd ~/MagicLantern
$ ~/MagicLantern/mle-tools/scripts/stagelibs.py core-math
~~~

The output should look like:

~~~
Staging core-math...
	Updating parts-base
	Updating parts-props
	Updating parts-roles
	Updating parts-sets
	Updating parts-stages
	Updating parts-actors
	Updating titles-imagetest
	Updating titles-modeltest
	Updating titles-hellocube
	Updating titles-cubetest
...Done
~~~

## Unit Testing

Unit tests exist for the core-math library, **mlmath**. Please refer to the [[Unit Testing]] wiki page.