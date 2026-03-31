# Running build command
The build ran successfully. Looking at the output, it first did clean, then checked for the `resource` directory (which didn't exist, so it skipped it) and then compiled the source file to `target\classes` directory.

Looking into the `target\classes` directory, it does look like the `ConsoleApp` class was compiled into the directory. Since, the source file only had a single class, only single class was compiled. However, it looks like that the test classes were not compiled.

<img width="1123" height="223" alt="image" src="https://github.com/user-attachments/assets/b6e8b8ab-05ff-4508-947e-d66982aa3dd0" />

Here's the raw output of the build:
```
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.fusesource.jansi.internal.JansiLoader in an unnamed module (file:/C:/Users/spokhare/.p2/pool/plugins/org.eclipse.m2e.maven.runtime_3.9.1101.20251020-1549/jars/jansi-2.4.2.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::staticFieldBase has been called by com.google.inject.internal.aop.HiddenClassDefiner (file:/C:/Users/spokhare/.p2/pool/plugins/org.eclipse.m2e.maven.runtime_3.9.1101.20251020-1549/jars/guice-5.1.0-classes.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.inject.internal.aop.HiddenClassDefiner
WARNING: sun.misc.Unsafe::staticFieldBase will be removed in a future release
[INFO] Scanning for projects...
[INFO] 
[INFO] [1m------------------------< [0;36medu.studio:maven-lab[0;1m >------------------------[m
[INFO] [1mBuilding maven-lab 0.0.1-SNAPSHOT[m
[INFO]   from pom.xml
[INFO] [1m--------------------------------[ jar ]---------------------------------[m
[INFO] 
[INFO] [1m--- [0;32mclean:3.2.0:clean[m [1m(default-clean)[m @ [36mmaven-lab[0;1m ---[m
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36mmaven-lab[0;1m ---[m
[INFO] skip non existing resourceDirectory C:\github-repo\maven-lab-8545-s26-sambhavp96\src\main\resources
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:compile[m [1m(default-compile)[m @ [36mmaven-lab[0;1m ---[m
[INFO] Recompiling the module because of [1mchanged source code[m.
[INFO] Compiling 1 source file with javac [debug target 25] to target\classes
[INFO] [1m------------------------------------------------------------------------[m
[INFO] [1;32mBUILD SUCCESS[m
[INFO] [1m------------------------------------------------------------------------[m
[INFO] Total time:  1.416 s
[INFO] Finished at: 2026-03-24T19:23:30-04:00
[INFO] [1m------------------------------------------------------------------------
```
Next, running clean command then clears all the pre-compiled code. So, it just deletes the `target` directory.

# Running maven test

After running the maven test, the console output shows that it compiles our source class & also the test class into the `target\test-classes` directory. A single test was run and passed successfully.

Here's the part of the output of test run:
```

[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running edu.studio.sample.[1mSampleTest[m
[INFO] [1;32mTests run: [0;1;32m1[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.077 s -- in edu.studio.sample.[1mSampleTest[m
[INFO] 
[INFO] Results:
[INFO] 
[INFO] [1;32mTests run: 1, Failures: 0, Errors: 0, Skipped: 0[m
```

Searching for the `plugin` keyword didn't yield any results. However, there are plugins like `resources:3.3.1:resources`, `compiler:3.13.0:compile` that ran when build command was executed.

# Deployment
After running the Maven build again with new configuration, the output displays that the build was a success. We can see and new plugin `jar:3.4.1:jar` that ran to build the output file. Browsing to the target directory, there are two need output files: `maven-lab-0.0.1-SNAPSHOT.jar` & `maven-lab-0.0.1-SNAPSHOT-jar-with-dependencies.jar`.

# Execution
After running the application, I get the following output:
<img width="1092" height="111" alt="image" src="https://github.com/user-attachments/assets/a60054cc-f852-4c2b-bb71-b36fa8e11180" />
