# Checkstyle

## Running goal: checkstyle:checkstyle
Running the build with the goal: `checkstyle:checkstyle`, it gave the following output:
<img width="1205" height="307" alt="image" src="https://github.com/user-attachments/assets/b2ddd3f2-4557-467a-a403-78aed35af35f" />
We can see that it noted three violations. It also generates this report html file, with more details, and allowing us to browse through the violations to better see what's causing them:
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
