To build it from console and from Android Studio, just have to do one extra step.

Goto `library` module > `build.gradle`.

Comment the below line
`apply from: 'https://raw.github.com/nisrulz/gradle-mvn-push/master/gradle-mvn-push.gradle'`

Thats it. Now you can build the whole project from Android Studio and console.