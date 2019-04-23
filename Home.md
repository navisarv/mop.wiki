### MOP (**M**apping **O**ptimizer **P**lugin)

***
## Table of contents

* [1. License](#1-license)
* [2. Overview](#2-overview)
* [3. Usage](#3-usage)
* [4. Configuration](#4-configuration)
## 1. License

See the [LICENSE](../blob/master/LICENSE) file for license rights and limitations (AGPL-3.0).

## 2. Overview

This is a javac plugin which can easily be plugged-in during compile process by just adding vm argument `-Xplugin:MOP` so that we just write mapping coding without any more `null` checks and instance creations and this plugin will take care adding null checks, instance creation statements in generated class file.

## 3. Usage

Your *Gradle* project can be configured to fetch current plugin from the sources below:
##### _build.gradle_ 
```groovy
buildscript {
    repositories {
        mavenCentral()
    }
    dependencies{
    classpath('com.github.navisarv:mop-gradle:1.0.1')
    }
}
... ... ...
... ... ...
apply plugin: 'mop-gradle'
```
##### dependencies.gradle
```groovy
compile('com.github.navisarv:mop-appliance:1.0.0')