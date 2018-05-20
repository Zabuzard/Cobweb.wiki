##### Table of Contents  
* [Overview](#overview)
* [Ant](#ant)
* [Dependencies](#dependencies)

# Overview

Compiling the backend can either be done manually or by using [Apache Ant][1] and the given `build.xml`.

# Ant

To compile the backend using _Apache Ant_ execute the `build.xml`. Available targets are

* `compile` - Compiles all `.java` files in the `src` and `test` directory into `.class` files and stores them in a `bin` directory
* `test` - Runs all files with a prefix of `Test.java` in the `test` directory using _JUnit_
* `checkstyle` - Checks the style of all `.java` files in the `src` and `test` directory using _Checkstyle_
* `doc` - Generates _javadoc_ for all classes in the `src` directory and stores it in a `doc` directory
* `jar` - Generates several `.jar` files
  * `xxx-src.jar` - All `.java` files, including the tests
  * `xxx-test.jar` - All `.class` files, including the tests
  * `xxx-doc.jar` - The _javadoc_ packed in a `jar`
  * `xxx.jar` - Runnable backend, without any libraries, they need to be included on the _classpath_
  * `xxx-standalone.jar` - Runnable backend, including all libraries
* `all` - Executes the targets `doc`, `test`, `checkstyle` and `jar`

The simplest is to just navigate to the `build.xml` and execute
```batch
ant all
```

# Dependencies

Cobweb has several dependencies on external libraries. They are all included in the `backend/lib/` directory. For manual compilation all those libraries need to be on the _classpath_.

The directory is organized in the following way
* `base` - Libraries needed to compile the application, excluding all _test_-files
  * `commons-compress` - [Apache Commons Compress][2] (_1.16.1_) for parsing compressed files like `gz` and `xz`
  * `eclipse-collections` - [Eclipse Collections][3] (_9.1.0_) for space and time optimizations
  * `gson` - [GSON][4] (_2.8.4_) for handling `JSON` in server requests and responses
  * `jdbc-sqlite` - [SQLite JDBC][5] (_3.21.0_) for connecting to an external database, can be exchanged by a different JDBC driver
  * `lexiSearch` - [LexiSearch][6] (_1.0_) for answering fuzzy prefix searches
  * `logback` - [SLF4J][7] (_1.7.25_) for logging and [LogBack][8] (_1.2.3_) as logger driver, can be exchanged by a different logger driver
  * `osm4j` - [osm4j-core][9] (_0.1.0_) and [osm4j-xml][10] (_0.1.1_) for handling `OSM` files
* `test` - Libraries needed to compile the _test_-files
  * `junit` - [JUnit](https://junit.org/) (_4.12_) and [Hamcrest](http://hamcrest.org/JavaHamcrest/) (_1.3_) which are used by _test_-files and the `test` target of the `build.xml`
* `misc` - Libraries needed for additional tasks
  * `checkstyle` - [Checkstyle](http://checkstyle.sourceforge.net/) (_8.3_) and its configuration file, needed for the `checkstyle` target of the `build.xml`

[1]: https://ant.apache.org/
[2]: https://commons.apache.org/proper/commons-compress/
[3]: https://www.eclipse.org/collections/
[4]: https://github.com/google/gson
[5]: https://github.com/xerial/sqlite-jdbc
[6]: https://github.com/ZabuzaW/LexiSearch
[7]: https://www.slf4j.org/
[8]: https://logback.qos.ch/
[9]: https://github.com/topobyte/osm4j-core
[10]: https://github.com/topobyte/osm4j-xml