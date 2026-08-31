# AGENTS.md

## Cursor Cloud specific instructions

AutoDoc is a single Java 8 Swing desktop application (`gov.nasa.cassini.Main`) that
substitutes `${keyword}` placeholders in `.docx`/`.pptx`/`.xlsx` templates using
docx4j 2.8.1. It has two modes: a GUI mode (no args) and a terminal/batch mode
(`textfile templatefile outputfile [true|false]`).

### Java version (critical)
- This code depends on `javax.xml.bind` (JAXB) and docx4j 2.8.1, which only work on
  **Java 8**. The base image ships Java 21 (`/usr/bin/java`), which does NOT have JAXB
  and will fail to compile/run. The startup/update script installs Temurin 8 to
  `/opt/java8`.
- Always build and run with Java 8. `/usr/bin/java` stays on Java 21 for other tools,
  so set it explicitly per shell:
  ```
  export JAVA_HOME=/opt/java8
  export PATH="$JAVA_HOME/bin:$PATH"
  ```

### Dependencies
- All third-party jars are committed under `lib/` (compile classpath) and the same
  classes/resources are unpacked under `bin/` (runtime classpath). There is no
  Maven/Gradle build and no network dependency fetch — do not add one.

### Build (compile)
- `compile.sh` compiles into the repo root and (with `jar` arg) builds the release jar.
  For a clean dev build into an `out/` dir instead:
  ```
  javac -d out -cp 'lib/*' src/*.java
  ```
  An "unreachable catch clause" warning is expected and harmless.

### Run
- Runtime classpath must include compiled classes, `lib/*`, AND `bin` (for docx4j
  resources such as `docx4j.properties`).
- Terminal mode (headless-friendly, best for automated checks):
  ```
  java -cp 'out:lib/*:bin' gov.nasa.cassini.Main \
    examples/example_textfile.txt examples/example_docx_template.docx /tmp/out.docx false
  ```
  The trailing `false` disables auto-open (there is no desktop file handler in batch
  contexts). The `log4j:WARN No appenders` lines are expected/benign.
- GUI mode requires an X display. A virtual display is available at `DISPLAY=:1`:
  ```
  DISPLAY=:1 java -cp 'out:lib/*:bin' gov.nasa.cassini.Main
  ```

### Tests / lint
- There is no automated test framework and no linter configured. `tests/` only holds
  sample input/template files, not a runnable suite. Validate changes by generating a
  document in terminal mode and confirming no `${...}` placeholders remain in the
  output (`unzip -p out.docx word/document.xml`).

### Notes / gotchas
- When a `${keyword}` from the text file is absent in the template, AutoDoc reports it
  as "keywords not found" (terminal) or an "Error log" dialog (GUI). This is
  informational, not a failure — the example files intentionally include an unused
  `${key}` line.
