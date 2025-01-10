# Pre-built

If you don't want to build the plugin yourself, please go to the [latest release](https://github.com/6gh/CoreProtect/releases/latest) and download the pre-built jar I made myself.

# How to build it yourself

The builds I made are built directly from the upstream source code using [IntelliJ IDEA](https://www.jetbrains.com/idea/). But if you want to be extra cautious, here are steps you can replicate to build the source on your own.

**Disclaimer: I am using IntelliJ IDEA Ultimate Edition. I do not know if you are able to replicate this 100% using community edition. Although I think you most likely can**

## Clone the repository

Clone the upstream repository at https://github.com/PlayPro/CoreProtect. You can use either `git clone` or clone it straight from Idea:

![image](https://github.com/user-attachments/assets/8f0f5e01-2ca6-495b-be0e-46a0b6b7c1ba)

![image](https://github.com/user-attachments/assets/3f2ec381-1131-4ed9-b057-982de808ef6a)

## Setup the project

When opening the project, Idea will ask if you want to use "Gradle" or "Maven". Choose "Maven" as I found this to be the easiest to setup.

![image](https://github.com/user-attachments/assets/7e095d26-5300-49e0-a49d-4755a97e17d0)

Also, if it asks you if you want to trust the project, choose "Trust Project"

![image](https://github.com/user-attachments/assets/7d91d9bc-6c64-4a4f-adab-b15a85492478)

## Change the version

Changing the version is quite simple. Open the file named `pom.xml` (at the root of the directory)

![image](https://github.com/user-attachments/assets/f6c6f391-f87f-4103-b7b4-a32175baec81)

Now change line 5 to contain version the latest version number (at the time of writing this, 23.1) and add "development" between `<project.branch></project.branch>`

![image](https://github.com/user-attachments/assets/19133c4c-3d44-4e2b-a8ce-9172604034c1)

Save the file, and now open the `build.gradle` file (also at the root of the directory)

![image](https://github.com/user-attachments/assets/df9062a0-3f6a-4e76-880f-5815e4019983)

Change line 10 to the latest version (again, 23.1 at the time of writing this), and add "development" in `projectBranch`

![image](https://github.com/user-attachments/assets/9785b936-63d3-4323-b9cc-279c376df744)

Save the file.

## Building the JAR

On the right hand side, click the "Maven" icon

![image](https://github.com/user-attachments/assets/57347868-8688-4534-8dce-4cbba2c93ac4)

In the sidebar that appears, expand CoreProtect > Lifecycle

![image](https://github.com/user-attachments/assets/31ffe780-a39a-4a5b-9dd2-bd792cf5a4a7)

Double click "clean" to run the clean task and ensure that the plugin is ready to be built. You will know when it is finished when it says "BUILD SUCCESS" in the terminal.

![image](https://github.com/user-attachments/assets/b2faf60b-6db2-4f5a-bf02-f53641fb4bb0)

Now double click "compile" and wait until it says "BUILD SUCCESS" again.

Finally, click "package" and wait again.

After the build succeeds, open the `target` folder and there you will see `original-CoreProtect-XX.X.jar`

![image](https://github.com/user-attachments/assets/96059c0e-0456-461e-9c6f-2ab98ce284d4)

Congratulations! You successfully built CoreProtect! Now drag this file (has original in the name) and place it in your plugins folder and you're good to go!