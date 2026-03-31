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


