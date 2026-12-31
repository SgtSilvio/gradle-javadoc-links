# Changelog

## 0.10.0

_2026-03-07_

### 🌟 Features
- Support platform dependencies with all supported Gradle versions 7.6+ (previously did not work with Gradle versions between 8.0 and 8.6)
- Properly annotate `JavadocLinksTask` as not worth to cache


## 0.9.0

_2025-11-04_

### 🌟 Features
- Support platform dependencies

### ℹ️ Miscellaneous
- Increase min required Gradle version to 7.6


## 0.8.0

_2023-10-03_

### ✨ Improvements
- Support libraries that are published with incomplete gradle metadata that misses the javadocElements variant
- Published artifacts are signed


## 0.7.0

_2023-07-01_

### ✨ Improvements
- Move from the old `com.github` to the new `io.github` namespace


## 0.6.0

_2022-12-03_

### 🌟 Features
- Compatibility with Gradle 7.5+


## 0.5.0

_2022-06-13_

### 🌟 Features
- Use proper providers for dependency resolution results as inputs when using Gradle versions >= 7.4
- Improve inputs when using Gradle versions < 7.4 to mimic the proper providers for dependency resolution results as good as possible
- Use toolchain Java version of javadoc task for creating the link to the JDK standard library (not the Java version of the running JVM)

### ✨ Improvements
- Declare urlProvider as input
- Build with Java 8 toolchain


## 0.4.1

_2021-06-20_

### 🐞 Bug fixes
- Fix a deadlock while resolving javadoc jar files of included build


## 0.4.0

_2021-06-06_

### 🌟 Features
- Linking offline for all dependencies via downloading javadoc jars


## 0.3.0

_2021-02-08_

### 🌟 Features
- Better support for dependencies substituted by included builds
- Better configuration (useDependenciesOf(configuration), urlProvider) directly at the task


## 0.2.0

_2021-01-25_

### 🌟 Features
- Support for included builds


## 0.1.1

_2020-06-06_


## 0.1.0

_2020-05-23_
