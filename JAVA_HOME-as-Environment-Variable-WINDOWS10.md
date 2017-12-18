# A. CONFIG

* Go to "System"
* then "advanced system settings"
* then "Environment Variables"
* Under "System variables"

## 1. Set JAVA_HOME Environment variable

* click the "New…"
* enter JAVA_HOME as "Variable name"
* and the path to your Java JDK directory e.g,. C:\Program Files\Java\jdk-9.0.1
* under "Variable value"

## 2. Update System PATH
* In “Environment Variables” window under "System variables" select Path
* Click on "Edit…"
* In "Edit environment variable" window click “New”
* Type in  %JAVA_HOME%\bin


# B. TEST
Open a new command prompt and type in:

```
javac -versión
```
this will print out the version of the java compiler 
if the Path variable is set correctly 

```
echo %JAVA_HOME%
```
this will print out the directory JAVA_HOME points to 
or empty line if the environment variable is not set correctly