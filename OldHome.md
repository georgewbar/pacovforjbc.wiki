# How to use PacovForJbc

You can instrument compiled `.class` files. Let's summarize how to instrument and output coverage information to files.

Let's assume we run on `MINGW64` on windows (but of course, you can use linux or windows depending on what you prefer). Assume that we have a maven project with folder structure like this:
```bash
<mvn-project-path>
- src 
   - main
     <main packages and classes>
   - test
     <test packages and classes>
- target
   <empty folder>
```

We will need to compile main classes and test classes. Then, we need to instrument the compiled main classes and run the compiled unit tests against the instrumented classes instead of the original (i.e., un-instrumented) main classes.

Assume we use Junit 5 for tests.

- `cd <mvn-project-path>`
- Create a `target/classes` directory if it does not exist: `mkdir -p target/classes`
- Compile main classes `javac -d target/classes $(find src/main/java -name "*.java")`

- Create a `target/test-classes` directory if it does not exist: `mkdir -p target/test-classes`
- Download `junit-platform-console-standalone-1.14.4.jar` from [maven central](https://repo1.maven.org/maven2/org/junit/platform/junit-platform-console-standalone/1.14.4/junit-platform-console-standalone-1.14.4.jar)
- Compile test classes using `junit-platform-console-standalone-1.14.4.jar` in the class path: `javac -d target/test-classes -cp "target/classes:/path/to/junit-platform-console-standalone-1.14.4.jar" $(find src/test/java -name "*.java")`

- Try to run the compiled tests against the original (un-instrumented) classes to make sure that the tests run correctly: `java -jar /path/to/junit-platform-console-standalone-1.14.4.jar --class-path "target/classes:target/test-classes" --scan-class-path` Note that if `"target/classes:target/test-classes"` does not work, try using `"target/classes;target/test-classes"` with semicolon `;` instead.

- Create three folders under `target`:  
  - `target\instrumented_classes`  for storing instrumented classes.
  - `target\cfgs` for storing control-flow graphs of instrumented classes, 
  - `target\logs` for storing coverage results after running tests against instrumented classes.

- Instrument the compiled original classes: `java -DcfgsDir='target\cfgs' -DlogDir='target\logs' -cp "/path/to/PaCovForJbc-1.0-SNAPSHOT-jar-with-dependencies.jar" 'pacovfor$jbc.entrypoints.Main' 'target\classes' 'target\instrumented_classes'`
- Run tests against instrumented classes: `java -DcfgsDir='target\cfgs' -DlogDir='target\logs' -jar /path/to/junit-platform-console-standalone-1.14.4.jar --class-path "target/instrumented_classes;target/test-classes;d:/path/to/PaCovForJbc-1.0-SNAPSHOT.jar" --scan-class-path` Note that if `;` does not work in `"target/instrumented_classes;target/test-classes;d:/path/to/PaCovForJbc-1.0-SNAPSHOT.jar"`, try colon `:` instead.

The coverage results will be output to `target\logs` for analysis.