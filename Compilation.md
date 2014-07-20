## Requirements 

JDK & Git installed and accessible.

You can use gradle wrapper(gradlew, included) instead of installing gradle.

## Clone Project

1. Open a command prompt.
2. Execute following commands.

>Commands

	$ git clone https://github.com/RoyalAliceAcademyOfSciences/SimElectricity.git
	$ cd SimElectricity/simElectricity/

## Build

1. Open a command prompt.
2. Execute following commands.

>Commands

**Windows:**

	$ gradlew clean setupCIWorkspace build

**GNU/Linux:**

	$ chmod +x gradlew
	$ ./gradlew clean setupCIWorkSpace build

**Mac OS X:**

	$ bash gradlew clean setupCIWorkspace build

If you see `BUILD FAILED`, check the error then try again.

## Artifacts

You can find artifacts by navigating to `build\libs`.

>Commands

	$ cd build/libs/
	$ ls -l