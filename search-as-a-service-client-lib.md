## How To Import client lib Jar in Eclipse IDE

* There are two method to import client lib Jar in Eclipse IDE are given below 👎 

### Method:-1

* Right click on your project->Build Path->Configure Build Path.

* Click on  libraries (its generally .jar file).

* Select Add External JARs.

* Select the jar file from the required folder.

* Click and Apply and Ok.

### Method:-2

* Right click on your project->properties->java build path

* select the libraries (its generally .jar file)

* click on the dropdown of the libraries to expand the settings-> select Add External JARs.

* Select the jar file from the required folder.

* Click and Apply and Ok.

## Add dependencies

* After Adding jar File we need to add dependencies in build.gradle file.

* click on your project->build.gradle-> dependencies

* Add dependencies in dependencies section

* For Example:

```

 dependencies {
    classpath "com.gorylenko.gradle-git-properties:gradle-git-properties:2.4.0-rc1"
    }

```



## creating collection