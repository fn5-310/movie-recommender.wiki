This page documents extra details of the project's development that don't fit in any other category and aren't relevant for `CONTRIBUTING.md`.

## SonarQube
SonarQube was used in the project, both as a recommended linter extension when using an IDE, and also SonarCloud which provides a pre-merge check for security implications. We integrated this as soon as we were able to, and it has helped to keep our code more secure.

<img width="735" height="436" alt="image" src="https://github.com/user-attachments/assets/9e1c9d80-fda3-462a-8c54-cc00c2fc715d" />

The above screenshot show SonarCloud returning no errors, as of the newest release tag.


## Snyk
Snyk is a platform used to find security vulnerabilities in the packages used. As shown from the image below, there were no vulnerabilities associated with the project, in any of the package files. A potential reason for this is that node.js has its own vulnerability checker against a public database via `npm audit`. Therefore, most of the packages now have two levels of scrutiny, under both Snyk and npm.

<img width="620" height="219" alt="snyk vulnerability screenshot" src="https://github.com/user-attachments/assets/01a5f1ac-0284-421b-b873-05915ec2b318" />

## CI/CD
There are currently three pre-merge CI checks on the project. As mentioned earlier, SonarCloud has a pre-merge check to ensure no issues or security vulnerabilities are detected. Snyk also provides its own CI check for checking package security. Finally, there is a CI check to ensure all tests pass by starting an Ubuntu instance, running the install script and running all tests for both client and server. Once all these are met, the PR is suitable for review.

Because this automated test check does not have a `.env` file of its own, it is important to note that **no test case should reach out to TMDB unmocked**, as no API key is provided.

### Automated test issue
While testing the workflow for the automated tests, there was one issue where the instance could not install the dependent packages due to a discrepancy in `package-lock.json`. For this reason it is important to always commit your `package-lock.json` whenever it is noted as changed. In the chance that the issue still isn't fixed and the workflow still fails, it is recommended to delete the `node_modules/` folder and `package-lock.json` file wherever the issue is present, and reinstall by running `npm install`, recommitting the lock file.

## Issue Labeling System
While we have adopted the default issue labels as they have fit into the project, we have also added some labels for additional context. The most commonly used labels are:
- `bug` - Any errors, crashing or otherwise unexpected behaviour from the website
- `enhancement` - Any additional tweaks or features not explicitly described in the original project brief
- `documentation` - Any changes required to the Wiki, `README.md`, `CONTRIBUTING.md` or `CODE_OF_CONDUCT.md`, e.g. grammatical/spelling errors, missing/unclear sections.
- `key task`- A major task as noted in the original Project Proposal, a key function for the website to fit the initial vision. Issues under this label will also define under which milestone (A1/A2) they are to be completed.
- `refactor` - Any change required to code that doesn't change external behaviour e.g. strict TS checking, restructuring, etc.

## Issue Types without Templates
For any issues that need to be submitted that don't have any relevant template, the issuer should strive to keep the formatting as even and consistent with the existing issue templates as possible.

## Issue Approval Process
The issue approval process is done in-person and online. During weekly meeting team members bring forward the additional features that they want to add, and the team reviews if it is worth pursuing considering time constraints and their additional workload. Issues can also be approved online, via group discussion, and typically approved before the issue is posted. In some select instances, an issue posted may have a comment indicating approval, if it were not discussed beforehand. This is still valid, and was likely done in the interest of time, not having to wait until the next meeting to discuss further.

## AI Usage
AI was used for development to assist in the creating of the boilerplate code that served as the template that all team members worked from. Furthermore, many team members used AI for guidance in their allocated tasks, to solve the best method for an implementation given time constraints, and troubleshoot common errors. This was especially valuable as many team members have never used Node, much less the MERN stack before, therefore this was their first time needing to familiarise with the new concepts.

AI was also used on some occasion for code review, for pointing out immediately blatant errors, speeding up workflow when no members were available.

AI was **not** used for documentation; the wiki, `README.md`, `CONTRIBUTING.md` and `CODE_OF_CONDUCT.md` are all manually drafted and edited.