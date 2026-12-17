You can limit the information displayed on the console with the following JVM properties:
* `-DlimitQuickPerfSqlInfoOnConsole=true` <br>
When a test fails, QuickPerf will not propose solutions to fix it and will not show the executed SQL.

* `-DlimitQuickPerfJvmInfoOnConsole=true` <br>
_@ProfileJvm_ displays the path of the JFR recording file, but not the JVM profiling data (allocation, garbage collection, throwables, compilation, code cache, JVM, hardware and OS).