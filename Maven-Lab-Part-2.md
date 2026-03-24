# Running build command
The build ran successfully. Looking at the output, it first did clean, then checked for the `resource` directory (which didn't exist, so it skipped it) and then compiled the source file to `target\classes` directory.

Looking into the `target\classes` directory, it does look like the target class was compiled into the directory. Since, the source file only had a single class, only single class was compiled. However, it looks like that the test classes were not compiled.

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
