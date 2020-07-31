* Version to use - 4.5.1

* Download link - https://services.gradle.org/distributions/gradle-4.5.1-bin.zip

* Steps to configure - https://gradle.org/install/

* In Git Bash, go to our cloned project location to execute gradle commands

### **Gradle basic commands**

* gradle wrapper (needed only if you have different gradle version in your machine)
> The Gradle wrapper allows us to run a build with a specified version and settings without the Gradle installation. This wrapper can be considered as a batch script on Windows and shell script for other OS. When we invoke the Gradle with the wrapper, it automatically downloads and builds the specified version.
* gradle tasks (to see all tasks runnable from root project)
> If using gradle wrapper - ./gradlew tasks or sh gradlew tasks
* gradle build (to build application)
> If using gradle wrapper - ./gradlew build or sh gradlew build
* gradle appRun (to run our application in localhost)
> If using gradle wrapper - ./gradlew appRun or sh gradlew appRun
To view application, url will be displayed in Git Bash once the appRun command is executed. Open the url in browser
* gradle appRunDebug (to run our application in localhost in debugging mode)
> If using gradle wrapper - ./gradlew appRunDebug or sh gradlew appRunDebug
To debug in eclipse, right click project > Debug as > Debug Configuration > Configure url and port as localhost and 5005 (port no will be shown in Git Bash once you execute appRunDebug). 
>Only after the eclipse starts debugging, the server will start in debug mode. Until that the app will wait to startup. So run the gradle debug command, then start debug mode in eclipse to start the app in debug mode.
* gradle appStop (to stop the app running in localhost)
> If using gradle wrapper - ./gradlew appStop or sh gradlew appStop
* gradle --stop (if gradle is failing with any weird errors, run this command to stop all gradle process and start the app/build again
> If using gradle wrapper - ./gradlew --stop