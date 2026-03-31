# Checkstyle

## Running goal: checkstyle:checkstyle

Running the build with the goal: `checkstyle:checkstyle`, it gave the following output:

<img width="1205" height="307" alt="image" src="https://github.com/user-attachments/assets/b2ddd3f2-4557-467a-a403-78aed35af35f" />

We can see that it noted three violations. It also generates this report html file in the `target/reports` directory, with more details, and allowing us to browse through the violations to better see what's causing them:

<img height="450" alt="image" src="https://github.com/user-attachments/assets/4f47e3e0-74f6-4754-93ce-c0953ecca18c" />

## Running goal: checkstyle:check

Next, after running with the goal: `checkstye:check`, the output was:

<img width="1173" height="367" alt="image" src="https://github.com/user-attachments/assets/c39fb074-7541-419c-8c38-b3628c659aa8" />

It again outlines the number of violations, the details about the violation without generating the html file. And, the build is still a success, as `checkstyle.failOnViolation` is set to `false`.

## Running goal: checkstyle:check with failOnViolation set to true

Changing the configuration, and then running the build again with the same goal, we get a new output:

<img width="1326" height="396" alt="image" src="https://github.com/user-attachments/assets/b612f440-3049-4d4c-9d87-784ed272993b" />

We can see that although it outputs the same violations, the build is also failing.

# Maven Site
## Running goal: site:site

Running the goal `site:site`, the build is successful, and generates multiple reports including `checkstyle`, `dependencies`, `plugin`, etc.

<img height="387" alt="image" src="https://github.com/user-attachments/assets/b8ca768b-a7de-415e-8047-51f0880ff18f" />

It also generates a html site with all the reports in the `target/site` repository:

<img height="472" alt="image" src="https://github.com/user-attachments/assets/cb714281-3944-4c62-9e7b-4df1c4529a68" />

We can browse through all the reports from the menu on the left.

# Importing [unirest-java](https://github.com/Kong/unirest-java)

## Lifecyle Phases

### clean

After executing clean phase of Maven build, we can see that the build runs successfully and that it processes 8 modules, and deletes target directory for each modules.

<img width="727" height="798" alt="image" src="https://github.com/user-attachments/assets/316b180e-a3a8-4ff7-b0d1-70764b887df0" />

### compile

After clean phase, we execute compile phase by running the build with `compiler:compile` goal. After executing the compile phase, the build compiles java source files for all the modules.

<img height="467" alt="image" src="https://github.com/user-attachments/assets/5715289d-5ea3-48d0-9391-b781a2ab052e" />

### package

After compilation, we execute the package phase by running the build with `jar:jar` goal. This phase generates JAR for each of the modules inside the `target` directory.

### verify

During the verify phase, it attempts to run license checks, code coverage and checkstlye, compile test code, run tests, package jar for each module. However, the testing of the `unirest-modules-jackson` module fails with 3 failures, which then skips other modules and fails the build.

<img height="488" alt="image" src="https://github.com/user-attachments/assets/a5618aaf-f997-4254-bf46-e9811c187218" />

### install

During this phase, Maven runs through the install lifecycle, which includes license header checks, Checkstyle validation, compilation of code, execution of unit tests, generation of JAR. However, again, the build fails during test execution of the unirest-modules-jackson module due to three failing unit tests. As a result, it skips all other modules, and stops the build with a failure.

<img width="1158" height="705" alt="image" src="https://github.com/user-attachments/assets/954d420e-97d6-4a88-875e-c8a95dd25eda" />

<img width="1190" height="749" alt="image" src="https://github.com/user-attachments/assets/496fe43a-b3a1-4d53-a35a-2dd40d5b1eca" />

The complete output:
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
[INFO] Inspecting build with total of 8 modules
[INFO] Installing Central Publishing features
[INFO] [1m------------------------------------------------------------------------[m
[INFO] [1mReactor Build Order:[m
[INFO] 
[INFO] unirest                                                            [pom]
[INFO] unirest-java-core                                                  [jar]
[INFO] unirest-modules-gson                                               [jar]
[INFO] unirest-modules-jackson                                            [jar]
[INFO] unirest-modules-jackson-legacy                                     [jar]
[INFO] unirest-modules-mocks                                              [jar]
[INFO] unirest-bdd-tests                                                  [jar]
[INFO] unirest-java-bom                                                   [pom]
[INFO] 
[INFO] [1m-------------------< [0;36mcom.konghq:unirest-java-parent[0;1m >-------------------[m
[INFO] [1mBuilding unirest 4.8.1-SNAPSHOT                                    [1/8][m
[INFO]   from pom.xml
[INFO] [1m--------------------------------[ pom ]---------------------------------[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\target\\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:checkstyle[m [1m(auto-checkstyle)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Skipping org.apache.maven.plugins:maven-checkstyle-plugin:3.6.0:checkstyle report goal
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:check[m [1m(auto-checkstyle)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] [1m>>> [0;32msource:3.3.1:jar[m [1m(attach-sources)[0;1m > [0;1mgenerate-sources[m @ [36munirest-java-parent[0;1m >>>[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\target\\jacoco.exec
[INFO] 
[INFO] [1m<<< [0;32msource:3.3.1:jar[m [1m(attach-sources)[0;1m < [0;1mgenerate-sources[m @ [36munirest-java-parent[0;1m <<<[m
[INFO] 
[INFO] 
[INFO] [1m--- [0;32msource:3.3.1:jar[m [1m(attach-sources)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] 
[INFO] [1m--- [0;32mjavadoc:3.8.0:jar[m [1m(attach-javadocs)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Not executing Javadoc as the project is not a Java classpath-capable package
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:report[m [1m(default-report)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:check[m [1m(default-check)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Skipping JaCoCo execution due to missing execution data file:C:\github-repo\unirest-java\target\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32minstall:3.1.2:install[m [1m(default-install)[m @ [36munirest-java-parent[0;1m ---[m
[INFO] Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-util/1.9.18/maven-resolver-util-1.9.18.pom
[INFO] Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-util/1.9.18/maven-resolver-util-1.9.18.pom (2.9 kB at 9.0 kB/s)
[INFO] Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver/1.9.18/maven-resolver-1.9.18.pom
[INFO] Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver/1.9.18/maven-resolver-1.9.18.pom (22 kB at 465 kB/s)
[INFO] Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-api/1.9.18/maven-resolver-api-1.9.18.pom
[INFO] Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-api/1.9.18/maven-resolver-api-1.9.18.pom (2.7 kB at 65 kB/s)
[INFO] Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-util/1.9.18/maven-resolver-util-1.9.18.jar
[INFO] Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-util/1.9.18/maven-resolver-util-1.9.18.jar (196 kB at 3.3 MB/s)
[INFO] Downloading from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-api/1.9.18/maven-resolver-api-1.9.18.jar
[INFO] Downloaded from central: https://repo.maven.apache.org/maven2/org/apache/maven/resolver/maven-resolver-api/1.9.18/maven-resolver-api-1.9.18.jar (157 kB at 3.1 MB/s)
[INFO] Installing C:\github-repo\unirest-java\pom.xml to C:\Users\spokhare\.m2\repository\com\konghq\unirest-java-parent\4.8.1-SNAPSHOT\unirest-java-parent-4.8.1-SNAPSHOT.pom
[INFO] 
[INFO] [1m--------------------< [0;36mcom.konghq:unirest-java-core[0;1m >--------------------[m
[INFO] [1mBuilding unirest-java-core 4.8.1-SNAPSHOT                          [2/8][m
[INFO]   from unirest\pom.xml
[INFO] [1m--------------------------------[ jar ]---------------------------------[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-java-core[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\unirest\\target\\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36munirest-java-core[0;1m ---[m
[INFO] skip non existing resourceDirectory C:\github-repo\unirest-java\unirest\src\main\resources
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:compile[m [1m(default-compile)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:checkstyle[m [1m(auto-checkstyle)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Rendering content with [1morg.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin[m
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:check[m [1m(auto-checkstyle)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:testResources[m [1m(default-testResources)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Copying 2 resources from src\test\resources to target\test-classes
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:testCompile[m [1m(default-testCompile)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] [1m--- [0;32msurefire:3.5.4:test[m [1m(default-test)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running kong.unirest.core.[1mBaseRequestTest[m
[INFO] [1;32mTests run: [0;1;32m9[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.132 s -- in kong.unirest.core.[1mBaseRequestTest[m
[INFO] Running kong.unirest.core.[1mBodyTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.014 s -- in kong.unirest.core.[1mBodyTest[m
[INFO] Running kong.unirest.core.[1mByteArrayPartTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.030 s -- in kong.unirest.core.[1mByteArrayPartTest[m
[INFO] Running kong.unirest.core.[1mCacheManagerTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.038 s -- in kong.unirest.core.[1mCacheManagerTest[m
[INFO] Running kong.unirest.core.[1mClientFactoryTest[m
[INFO] [1;32mTests run: [0;1;32m1[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.016 s -- in kong.unirest.core.[1mClientFactoryTest[m
[INFO] Running kong.unirest.core.[1mCompoundInterceptorTest[m
Mockito is currently self-attaching to enable the inline-mock-maker. This will no longer work in future releases of the JDK. Please add Mockito as an agent to your build as described in Mockito's documentation: https://javadoc.io/doc/org.mockito/mockito-core/latest/org.mockito/org/mockito/Mockito.html#0.3
WARNING: A Java agent has been loaded dynamically (C:\Users\spokhare\.m2\repository\net\bytebuddy\byte-buddy-agent\1.17.7\byte-buddy-agent-1.17.7.jar)
WARNING: If a serviceability tool is in use, please run with -XX:+EnableDynamicAgentLoading to hide this warning
WARNING: If a serviceability tool is not in use, please run with -Djdk.instrument.traceUsage for more information
WARNING: Dynamic loading of agents will be disallowed by default in a future release
Java HotSpot(TM) 64-Bit Server VM warning: Sharing is only supported for boot loader classes because bootstrap classpath has been appended
[INFO] [1;32mTests run: [0;1;32m8[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.951 s -- in kong.unirest.core.[1mCompoundInterceptorTest[m
[INFO] Running kong.unirest.core.[1mConfigTest[m
[INFO] [1;32mTests run: [0;1;32m12[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.487 s -- in kong.unirest.core.[1mConfigTest[m
[INFO] Running kong.unirest.core.[1mContentTypeTest[m
[INFO] [1;32mTests run: [0;1;32m3[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.009 s -- in kong.unirest.core.[1mContentTypeTest[m
[INFO] Running kong.unirest.core.[1mFilePartTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in kong.unirest.core.[1mFilePartTest[m
[INFO] Running kong.unirest.core.[1mHeaderEntryTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.015 s -- in kong.unirest.core.[1mHeaderEntryTest[m
[INFO] Running kong.unirest.core.[1mHeadersTest[m
[INFO] [1;32mTests run: [0;1;32m8[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.024 s -- in kong.unirest.core.[1mHeadersTest[m
[INFO] Running kong.unirest.core.[1mHttpMethodTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.006 s -- in kong.unirest.core.[1mHttpMethodTest[m
[INFO] Running kong.unirest.core.[1mInputStreamPartTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.[1mInputStreamPartTest[m
[INFO] Running kong.unirest.core.java.[1mSseResponseHandlerTest[m
[INFO] [1;32mTests run: [0;1;32m11[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.175 s -- in kong.unirest.core.java.[1mSseResponseHandlerTest[m
[INFO] Running kong.unirest.core.json.[1mCoreFactoryTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.082 s -- in kong.unirest.core.json.[1mCoreFactoryTest[m
[INFO] Running kong.unirest.core.[1mMonitorWrapperTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.core.[1mMonitorWrapperTest[m
[INFO] Running kong.unirest.core.[1mPagedListTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.085 s -- in kong.unirest.core.[1mPagedListTest[m
[INFO] Running kong.unirest.core.[1mParamPartTest[m
[INFO] [1;32mTests run: [0;1;32m5[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.core.[1mParamPartTest[m
[INFO] Running kong.unirest.core.[1mPathTest[m
[INFO] [1;32mTests run: [0;1;32m5[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.013 s -- in kong.unirest.core.[1mPathTest[m
[INFO] Running kong.unirest.core.[1mRequestFactoryTest[m
[INFO] [1;32mTests run: [0;1;32m9[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.147 s -- in kong.unirest.core.[1mRequestFactoryTest[m
[INFO] Running kong.unirest.core.[1mResponseUtilsTest[m
[INFO] [1;32mTests run: [0;1;32m3[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.023 s -- in kong.unirest.core.[1mResponseUtilsTest[m
[INFO] Running kong.unirest.core.[1mRetryStrategyTest[m
[INFO] [1;32mTests run: [0;1;32m6[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.050 s -- in kong.unirest.core.[1mRetryStrategyTest[m
[INFO] Running kong.unirest.core.[1mUnibodyStringTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.008 s -- in kong.unirest.core.[1mUnibodyStringTest[m
[INFO] Running kong.unirest.core.[1mUniByteArrayBodyTest[m
[INFO] [1;32mTests run: [0;1;32m2[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.005 s -- in kong.unirest.core.[1mUniByteArrayBodyTest[m
[INFO] Running kong.unirest.core.[1mUnirestInstanceTest[m
[INFO] [1;32mTests run: [0;1;32m1[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.044 s -- in kong.unirest.core.[1mUnirestInstanceTest[m
[INFO] Running kong.unirest.core.[1mUriFormatterTest[m
[INFO] [1;32mTests run: [0;1;32m5[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.012 s -- in kong.unirest.core.[1mUriFormatterTest[m
[INFO] Running kong.unirest.core.[1mUtilTest[m
[INFO] [1;32mTests run: [0;1;32m5[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.021 s -- in kong.unirest.core.[1mUtilTest[m
[INFO] 
[INFO] Results:
[INFO] 
[INFO] [1;32mTests run: 125, Failures: 0, Errors: 0, Skipped: 0[m
[INFO] 
[INFO] 
[INFO] [1m--- [0;32mjar:3.1.0:jar[m [1m(default-jar)[m @ [36munirest-java-core[0;1m ---[m
[INFO] 
[INFO] [1m>>> [0;32msource:3.3.1:jar[m [1m(attach-sources)[0;1m > [0;1mgenerate-sources[m @ [36munirest-java-core[0;1m >>>[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-java-core[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\unirest\\target\\jacoco.exec
[INFO] 
[INFO] [1m<<< [0;32msource:3.3.1:jar[m [1m(attach-sources)[0;1m < [0;1mgenerate-sources[m @ [36munirest-java-core[0;1m <<<[m
[INFO] 
[INFO] 
[INFO] [1m--- [0;32msource:3.3.1:jar[m [1m(attach-sources)[m @ [36munirest-java-core[0;1m ---[m
[INFO] 
[INFO] [1m--- [0;32mjavadoc:3.8.0:jar[m [1m(attach-javadocs)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: C:\github-repo\unirest-java\unirest\target\unirest-java-core-4.8.1-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:report[m [1m(default-report)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:check[m [1m(default-check)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Skipping JaCoCo execution due to missing execution data file:C:\github-repo\unirest-java\unirest\target\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32minstall:3.1.2:install[m [1m(default-install)[m @ [36munirest-java-core[0;1m ---[m
[INFO] Installing C:\github-repo\unirest-java\unirest\pom.xml to C:\Users\spokhare\.m2\repository\com\konghq\unirest-java-core\4.8.1-SNAPSHOT\unirest-java-core-4.8.1-SNAPSHOT.pom
[INFO] Installing C:\github-repo\unirest-java\unirest\target\unirest-java-core-4.8.1-SNAPSHOT.jar to C:\Users\spokhare\.m2\repository\com\konghq\unirest-java-core\4.8.1-SNAPSHOT\unirest-java-core-4.8.1-SNAPSHOT.jar
[INFO] Installing C:\github-repo\unirest-java\unirest\target\unirest-java-core-4.8.1-SNAPSHOT-sources.jar to C:\Users\spokhare\.m2\repository\com\konghq\unirest-java-core\4.8.1-SNAPSHOT\unirest-java-core-4.8.1-SNAPSHOT-sources.jar
[INFO] Installing C:\github-repo\unirest-java\unirest\target\unirest-java-core-4.8.1-SNAPSHOT-javadoc.jar to C:\Users\spokhare\.m2\repository\com\konghq\unirest-java-core\4.8.1-SNAPSHOT\unirest-java-core-4.8.1-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] [1m------------------< [0;36mcom.konghq:unirest-modules-gson[0;1m >-------------------[m
[INFO] [1mBuilding unirest-modules-gson 4.8.1-SNAPSHOT                       [3/8][m
[INFO]   from unirest-modules-gson\pom.xml
[INFO] [1m--------------------------------[ jar ]---------------------------------[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\unirest-modules-gson\\target\\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Copying 1 resource from src\main\resources to target\classes
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:compile[m [1m(default-compile)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:checkstyle[m [1m(auto-checkstyle)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Rendering content with [1morg.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin[m
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:check[m [1m(auto-checkstyle)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:testResources[m [1m(default-testResources)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Copying 1 resource from src\test\resources to target\test-classes
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:testCompile[m [1m(default-testCompile)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] [1m--- [0;32msurefire:3.5.4:test[m [1m(default-test)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running kong.unirest.modules.gson.[1mGsonCoreFactoryTest[m
[INFO] [1;32mTests run: [0;1;32m3[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.139 s -- in kong.unirest.modules.gson.[1mGsonCoreFactoryTest[m
[INFO] Running kong.unirest.modules.gson.[1mGsonObjectMapperTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.040 s -- in kong.unirest.modules.gson.[1mGsonObjectMapperTest[m
[INFO] Running kong.unirest.modules.gson.[1mJSONArrayTest[m
[INFO] [1;32mTests run: [0;1;32m38[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.227 s -- in kong.unirest.modules.gson.[1mJSONArrayTest[m
[INFO] Running kong.unirest.modules.gson.[1mJsonObjectMapperTest[m
[INFO] [1;32mTests run: [0;1;32m27[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.068 s -- in kong.unirest.modules.gson.[1mJsonObjectMapperTest[m
[INFO] Running kong.unirest.modules.gson.[1mJSONObjectTest[m
[INFO] [1;32mTests run: [0;1;32m55[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.136 s -- in kong.unirest.modules.gson.[1mJSONObjectTest[m
[INFO] Running kong.unirest.modules.gson.[1mJSONPointerTest[m
[INFO] [1;32mTests run: [0;1;32m23[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.086 s -- in kong.unirest.modules.gson.[1mJSONPointerTest[m
[INFO] 
[INFO] Results:
[INFO] 
[INFO] [1;32mTests run: 150, Failures: 0, Errors: 0, Skipped: 0[m
[INFO] 
[INFO] 
[INFO] [1m--- [0;32mjar:3.1.0:jar[m [1m(default-jar)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] 
[INFO] [1m>>> [0;32msource:3.3.1:jar[m [1m(attach-sources)[0;1m > [0;1mgenerate-sources[m @ [36munirest-modules-gson[0;1m >>>[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\unirest-modules-gson\\target\\jacoco.exec
[INFO] 
[INFO] [1m<<< [0;32msource:3.3.1:jar[m [1m(attach-sources)[0;1m < [0;1mgenerate-sources[m @ [36munirest-modules-gson[0;1m <<<[m
[INFO] 
[INFO] 
[INFO] [1m--- [0;32msource:3.3.1:jar[m [1m(attach-sources)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] 
[INFO] [1m--- [0;32mjavadoc:3.8.0:jar[m [1m(attach-javadocs)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Skipping javadoc generation, everything is up to date.
[INFO] Building jar: C:\github-repo\unirest-java\unirest-modules-gson\target\unirest-modules-gson-4.8.1-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:report[m [1m(default-report)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Skipping JaCoCo execution due to missing execution data file.
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:check[m [1m(default-check)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Skipping JaCoCo execution due to missing execution data file:C:\github-repo\unirest-java\unirest-modules-gson\target\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32minstall:3.1.2:install[m [1m(default-install)[m @ [36munirest-modules-gson[0;1m ---[m
[INFO] Installing C:\github-repo\unirest-java\unirest-modules-gson\pom.xml to C:\Users\spokhare\.m2\repository\com\konghq\unirest-modules-gson\4.8.1-SNAPSHOT\unirest-modules-gson-4.8.1-SNAPSHOT.pom
[INFO] Installing C:\github-repo\unirest-java\unirest-modules-gson\target\unirest-modules-gson-4.8.1-SNAPSHOT.jar to C:\Users\spokhare\.m2\repository\com\konghq\unirest-modules-gson\4.8.1-SNAPSHOT\unirest-modules-gson-4.8.1-SNAPSHOT.jar
[INFO] Installing C:\github-repo\unirest-java\unirest-modules-gson\target\unirest-modules-gson-4.8.1-SNAPSHOT-sources.jar to C:\Users\spokhare\.m2\repository\com\konghq\unirest-modules-gson\4.8.1-SNAPSHOT\unirest-modules-gson-4.8.1-SNAPSHOT-sources.jar
[INFO] Installing C:\github-repo\unirest-java\unirest-modules-gson\target\unirest-modules-gson-4.8.1-SNAPSHOT-javadoc.jar to C:\Users\spokhare\.m2\repository\com\konghq\unirest-modules-gson\4.8.1-SNAPSHOT\unirest-modules-gson-4.8.1-SNAPSHOT-javadoc.jar
[INFO] 
[INFO] [1m-----------------< [0;36mcom.konghq:unirest-modules-jackson[0;1m >-----------------[m
[INFO] [1mBuilding unirest-modules-jackson 4.8.1-SNAPSHOT                    [4/8][m
[INFO]   from unirest-modules-jackson\pom.xml
[INFO] [1m--------------------------------[ jar ]---------------------------------[m
[INFO] 
[INFO] [1m--- [0;32mlicense:1.8.0:format[m [1m(default)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Updating license headers...
[INFO] 
[INFO] [1m--- [0;32mjacoco:0.8.12:prepare-agent[m [1m(default-prepare-agent)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] argLine set to -javaagent:C:\\Users\\spokhare\\.m2\\repository\\org\\jacoco\\org.jacoco.agent\\0.8.12\\org.jacoco.agent-0.8.12-runtime.jar=destfile=C:\\github-repo\\unirest-java\\unirest-modules-jackson\\target\\jacoco.exec
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:resources[m [1m(default-resources)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Copying 1 resource from src\main\resources to target\classes
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:compile[m [1m(default-compile)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:checkstyle[m [1m(auto-checkstyle)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Rendering content with [1morg.apache.maven.skins:maven-fluido-skin:jar:2.0.0-M9 skin[m
[INFO] Starting audit...
Audit done.
[INFO] 
[INFO] [1m--- [0;32mcheckstyle:3.6.0:check[m [1m(auto-checkstyle)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Starting audit...
Audit done.
[INFO] You have 0 Checkstyle violations.
[INFO] 
[INFO] [1m--- [0;32mresources:3.3.1:testResources[m [1m(default-testResources)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Copying 1 resource from src\test\resources to target\test-classes
[INFO] 
[INFO] [1m--- [0;32mcompiler:3.13.0:testCompile[m [1m(default-testCompile)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Nothing to compile - all classes are up to date.
[INFO] 
[INFO] [1m--- [0;32msurefire:3.5.4:test[m [1m(default-test)[m @ [36munirest-modules-jackson[0;1m ---[m
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running kong.unirest.modules.jackson.[1mJacksonCoreFactoryTest[m
[INFO] [1;32mTests run: [0;1;32m3[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.215 s -- in kong.unirest.modules.jackson.[1mJacksonCoreFactoryTest[m
[INFO] Running kong.unirest.modules.jackson.[1mJacksonObjectMapperTest[m
[INFO] [1;32mTests run: [0;1;32m4[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.160 s -- in kong.unirest.modules.jackson.[1mJacksonObjectMapperTest[m
[INFO] Running kong.unirest.modules.jackson.[1mJacksonTimeTests[m
[INFO] [1;32mTests run: [0;1;32m25[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.157 s -- in kong.unirest.modules.jackson.[1mJacksonTimeTests[m
[INFO] Running kong.unirest.modules.jackson.[1mJSONArrayTest[m
[INFO] [1;32mTests run: [0;1;32m38[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.107 s -- in kong.unirest.modules.jackson.[1mJSONArrayTest[m
[INFO] Running kong.unirest.modules.jackson.[1mJSONObjectTest[m
[ERROR] [1;31mTests [0;1mrun: [0;1m55[m, [1;31mFailures: [0;1;31m3[m, Errors: 0, Skipped: 0, Time elapsed: 0.111 s[1;31m <<< FAILURE![m -- in kong.unirest.modules.jackson.[1mJSONObjectTest[m
[ERROR] kong.unirest.modules.jackson.JSONObjectTest.nullsAreSerializedOnPretty -- Time elapsed: 0.005 s <<< FAILURE!
org.opentest4j.AssertionFailedError: 
expected: <{
  "key1" : "value",
  "key2" : null
}> but was: <{
  "key1" : "value",
  "key2" : null
}>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at kong.unirest.modules.jackson.JSONObjectTest.nullsAreSerializedOnPretty(JSONObjectTest.java:128)
	at java.base/java.lang.reflect.Method.invoke(Method.java:565)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1604)

[ERROR] kong.unirest.modules.jackson.JSONObjectTest.toStringItIndent -- Time elapsed: 0.001 s <<< FAILURE!
org.opentest4j.AssertionFailedError: 
expected: <{
  "foo" : 42,
  "bar" : true
}> but was: <{
  "foo" : 42,
  "bar" : true
}>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at kong.unirest.modules.jackson.JSONObjectTest.toStringItIndent(JSONObjectTest.java:318)
	at java.base/java.lang.reflect.Method.invoke(Method.java:565)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1604)

[ERROR] kong.unirest.modules.jackson.JSONObjectTest.writerIndent -- Time elapsed: 0.001 s <<< FAILURE!
org.opentest4j.AssertionFailedError: 
expected: <{
  "foo" : 42,
  "bar" : true
}> but was: <{
  "foo" : 42,
  "bar" : true
}>
	at org.junit.jupiter.api.AssertionFailureBuilder.build(AssertionFailureBuilder.java:151)
	at org.junit.jupiter.api.AssertionFailureBuilder.buildAndThrow(AssertionFailureBuilder.java:132)
	at org.junit.jupiter.api.AssertEquals.failNotEqual(AssertEquals.java:197)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:182)
	at org.junit.jupiter.api.AssertEquals.assertEquals(AssertEquals.java:177)
	at org.junit.jupiter.api.Assertions.assertEquals(Assertions.java:1145)
	at kong.unirest.modules.jackson.JSONObjectTest.writerIndent(JSONObjectTest.java:358)
	at java.base/java.lang.reflect.Method.invoke(Method.java:565)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1604)
	at java.base/java.util.ArrayList.forEach(ArrayList.java:1604)

[INFO] Running kong.unirest.modules.jackson.[1mJSONPointerTest[m
[INFO] [1;32mTests run: [0;1;32m23[m, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.045 s -- in kong.unirest.modules.jackson.[1mJSONPointerTest[m
[INFO] 
[INFO] Results:
[INFO] 
[ERROR] [1;31mFailures: [m
[ERROR] [1;31m  JSONObjectTest.nullsAreSerializedOnPretty:128 expected: <{
  "key1" : "value",
  "key2" : null
}> but was: <{
  "key1" : "value",
  "key2" : null
}>[m
[ERROR] [1;31m  JSONObjectTest.toStringItIndent:318 expected: <{
  "foo" : 42,
  "bar" : true
}> but was: <{
  "foo" : 42,
  "bar" : true
}>[m
[ERROR] [1;31m  JSONObjectTest.writerIndent:358 expected: <{
  "foo" : 42,
  "bar" : true
}> but was: <{
  "foo" : 42,
  "bar" : true
}>[m
[INFO] 
[ERROR] [1;31mTests run: 148, Failures: 3, Errors: 0, Skipped: 0[m
[INFO] 
[INFO] [1m------------------------------------------------------------------------[m
[INFO] [1mReactor Summary for unirest 4.8.1-SNAPSHOT:[m
[INFO] 
[INFO] unirest ............................................ [1;32mSUCCESS[m [  3.598 s]
[INFO] unirest-java-core .................................. [1;32mSUCCESS[m [  5.681 s]
[INFO] unirest-modules-gson ............................... [1;32mSUCCESS[m [  2.918 s]
[INFO] unirest-modules-jackson ............................ [1;31mFAILURE[m [  2.194 s]
[INFO] unirest-modules-jackson-legacy ..................... [1;33mSKIPPED[m
[INFO] unirest-modules-mocks .............................. [1;33mSKIPPED[m
[INFO] unirest-bdd-tests .................................. [1;33mSKIPPED[m
[INFO] unirest-java-bom ................................... [1;33mSKIPPED[m
[INFO] [1m------------------------------------------------------------------------[m
[INFO] [1;31mBUILD FAILURE[m
[INFO] [1m------------------------------------------------------------------------[m
[INFO] Total time:  14.778 s
[INFO] Finished at: 2026-03-31T16:11:12-04:00
[INFO] [1m------------------------------------------------------------------------[m
[ERROR] Failed to execute goal [32morg.apache.maven.plugins:maven-surefire-plugin:3.5.4:test[m [1m(default-test)[m on project [36munirest-modules-jackson[m: [1;31mThere are test failures.[m
[ERROR] [1;31m[m
[ERROR] [1;31mSee C:\github-repo\unirest-java\unirest-modules-jackson\target\surefire-reports for the individual test results.[m
[ERROR] [1;31mSee dump files (if any exist) [date].dump, [date]-jvmRun[N].dump and [date].dumpstream.[m
[ERROR] -> [1m[Help 1][m
[ERROR] 
[ERROR] To see the full stack trace of the errors, re-run Maven with the [1m-e[m switch.
[ERROR] Re-run Maven using the [1m-X[m switch to enable full debug logging.
[ERROR] 
[ERROR] For more information about the errors and possible solutions, please read the following articles:
[ERROR] [1m[Help 1][m http://cwiki.apache.org/confluence/display/MAVEN/MojoFailureException
[ERROR] 
[ERROR] After correcting the problems, you can resume the build with the command
[ERROR]   [1mmvn <args> -rf :unirest-modules-jackson[m
```
