# Requirements
- Java 17
- MySQL/MariaDB
- 2GB Ram

# Setup
## Notice
First we need to decide if you want to use a development build or a release build.<br>
Incase of a release build download the JAR from [here](https://github.com/Ree6-Applications/Ree6/releases/latest)<br>
Incase of a development build download the JAR from the latest Github Java CI action [here](https://github.com/Ree6-Applications/Ree6/actions/workflows/cli.yml)

Either way you will have to download the Ree6-[x.x.x]-jar-with-dependencies.jar

## Setup
If you have downloaded the right jar the only thing you need to do is to run it.<br>
Incase that you have a headless installation of Java you will need to use this JVM Argument:<br>
```-Djava.awt.headless=true```
<br><br>
After runinng the jar you will need to update the configuration file check out [this](https://github.com/Ree6-Applications/Ree6/wiki/Configurations#config-file) for instructions.

This should conclude all you need to selfhost Ree6!