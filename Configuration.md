Wrapper:
Each Wrapper is tied to a specific version of Gradle, so when you first run one of the commands above for a given Gradle version, it will download the corresponding Gradle distribution and use it to execute the build

./gradlew indicates you are using a Gradle wrapper. Each Wrapper is tied to a specific version of Gradle
If you were using Gradle without the wrapper you would have installed Gradle. (C:\windows\
Gradle)
 In both cases, you are using Gradle, but the former is more convenient and ensures version consistency across different machines.
always prefer ./gradlew build over Gradle build

.gradle --->local the cache


Gradle Tasks 
<Image>
Gradle tasks show available built-in tasks
what tasks are you seeing based on what plugins are in the build script(build.gradle) written in Gradle Groovy DSL ( domain Specific Language)
There are some defaults as we choose the language is Java.
Plugins add more tasks 

gradlew task-name




Gradle is a build tool,
--- compiling testing and packaging application
What to do is written in the build script build.gradle
-do not compile again if everything is compiled .. do not run test cases
In place of XML. Gradle is written in a programming language(Grovy, Kotlin)
Gradle is much faster than Maven
Most popular



