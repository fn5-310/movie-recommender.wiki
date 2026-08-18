This page documents extra details of the project's development that don't fit in any other category and aren't relevant for `CONTRIBUTING.md`.

## SonarQube
SonarQube was used in the project, both as a recommended linter extension when using an IDE, and also SonarCloud which provides a pre-merge check for security implications. We integrated this as soon as we were able to, and it has helped to keep our code more secure.

## Snyk
Snyk is a platform used to find security vulnerabilities in the packages used. As shown from the image below, there were no vulnerabilities associated with the project, in any of the package files. A potential reason for this is that node.js has its own vulnerability checker against a public database via `npm audit`. Therefore, most of the packages now have two levels of scrutiny, under both Snyk and npm.

<img width="1241" height="438" alt="snyk vulnerability screenshot" src="https://github.com/user-attachments/assets/01a5f1ac-0284-421b-b873-05915ec2b318" />

## CI/CD
There are currently three pre-merge CI checks on the project. As mentioned earlier, SonarCloud has a pre-merge check to ensure no issues or security vulnerabilities are detected. Snyk also provides its own CI check for checking package security. Finally, there is a CI check to ensure all tests pass by starting an Ubuntu instance, running the install script and running all tests for both client and server. Once all these are met, the PR is suitable for review.

Because this automated test check does not have a `.env` file of its own, it is important to note that **no test case should reach out to TMDB unmocked**, as no API key is provided.

### Automated test issue
While testing the workflow for the automated tests, there was one issue where the instance could not install the dependent packages due to a discrepancy in `package-lock.json`. For this reason it is important to always commit your `package-lock.json` whenever it is noted as changed. In the chance that the issue still isn't fixed and the workflow still fails, it is recommended to delete the `node_modules/` folder and `package-lock.json` file wherever the issue is present, and reinstall by running `npm install`, recommitting the lock file.

## Issue Labeling System
## Issue Approval Process
## AI Usage