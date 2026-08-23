This page documents instances of not following the intended workflow during development. The issue is noted, as well as the action taken to ensure that it doesn't happen again.

---
## Using a shared-repo model instead of fork-and-pull
There have been 2 instances for which we have merged PRs using a branch instead of from a forked repo.

The first was before proper consideration for the process - we were under the impression that the fork-and-pull model was for contributors that weren't part of the group, e.g. for A2. This is because the setup involved being part of the same GitHub organisation with elevated permissions, therefore it felt more practical to use branches, as we typically do with previous university projects.

The first instance was the initial merge of the website template. We were not aware of the requirement of fork-and-pull at this time, and some members of the team didn't know how to fork the repo. After this, we all, during an in-person meeting, clarified the workflow, and were on the same page regarding forking. Therefore, we weren't expecting any other issues relating to this.

The second instance was when adding the SonarCloud quality gate badge to the `README.md`. Because it was such a small commit, it was reviewed without much consideration for whether the branch was on the organisation repo or the forked repo. The suspected cause is making a branch on the IDE without correctly verifying which repo was being worked on (making a new branch on the organisation repo, not the fork). This was discovered later, and the team altogether was briefed on the incident, enforcing the need to ensure they are working on the forked repo.

---
## Using a merge commit vs squashing
Similar to above, many of the team didn't know what or how to squash merge. The two earliest PRs were merge commits, before the team learned of the requirement to squash, and we were briefed in a weekend and in online messages how the workflow should be, including squashing to merge. This has been effective up to this point, and all PRs since then have been squash-merged.

A more recent incident of this occurring was done without consideration, possibly in regards to other project happening concurrently that don't require squash merging. To rememdy this, the option to merge-commit was disabled, as the brief seems to specify specifically for squash merging in all cases - therefore other methods aren't needed.

---
## Not implementing test cases for code implementations
The requirement for test cases wasn't clarified within the team for a while, until some time after merging the template onto `main`. Many members of the team weren't familiar with Node or the MERN stack, and we generally were unsure of how to proceed in regard to creating tests.

One member of the team did research and found `vitest` as a potential testing framework that would work for the project. However, because no one had used this before, it was crucial to do some sandboxing to ensure
- (a) this was suitable for the project and
- (b) they were familiar enough to make example test cases that could be modified and replicated by other members of the team.

In this time, due to time constraints and other dependent implementations, there was one PR that went through before the test library implementation, which added the search bar component and converted the React code from JavaScript to TypeScript. After this, the test implementations were able to go through, and all future code implementations have the requirement for added test cases.

Regarding the search bar component, there were some basic test cases added for them with the test case implementation, however there is the opportunity to add extra test cases at a later date.

---
## Not having corresponding issue with PR

Of the pull requests that were merged into the organisation's `main`, two did not have a corresponding issue.

The first was the initial template merge, which as previously mentioned we were focused on having a template, and with less regard to the proper workflow; at this point we would've considered there's no actual "issue" to assign, so the merge would've gone through regardless. Since then, we've reconsidered the approach and created labels to denote key tasks, therefore we can justify tasks being documented in GitHub issues.

The second time was the aforementioned SonarCloud badge on the `README.md`. This didn't have a particularly valuable addition aside from having a display to look more official, such as other repositories which often have multiple badges. As it was a quick one-line addition that didn't affect the code, we did not have an issue for it. While technically incorrect for workflow, the impact is small enough to not affect the project detrimentally. Furthermore, we do not intend to include any other badges, therefore this circumstance is an exception, and will not occur again.

---
## Not using issue/PR templates
Before the issue/PR templates were created and merged, the formatting of the pull requests and issues were inconsistent and lacking, on occasion being entirely empty. This is no longer an issue because the issue templates are expansive enough to go over most cases, and the PR template is automatically provided and reasonably well-encompassing for the information the code reviewer needs to know. Nonetheless, the team was briefed to always use the pull request template, and to properly format their issues should they choose to forgo the issue templates for any reason, being as informative and concise as possible.

---
## Closing Wrong Issues
In one instance, the closing keywords were applied to the incorrect issue when a PR was merged into main. Somehow, the issue was also able to be closed from a merge in a fork repo that didn't interact with the organisation repo at all. The issue was reverted with justification, and the correct issue closed.

This happened a second time for the exact same issue and similar pull request, but this was also reverted.

From this, the team and the person who caused the initial problem were prompted to double-check the issue they link to their PR is correct, and to edit their comment if need be.

--
## Potential Improvements
Although these features weren't explicitly required by the assignment, the project may have benefited by enforcing uniformity for the below actions:

### Branch Name Conventions
Although the general concept of branch naming is familiar enough, it is not uniform between all contributors. Some people use category prefixes (e.g. `feature/` or `fix/`), while others do not. Having this be clear would've set a very uniform precedent for documentation and future contributors.

### Code review Uniformity
There was no defined protocol for how to conduct a code review. While we believe all members acted in good faith and performed to the best of their ability, this standard isn't set consistently, and in some cases may have added minor bugs between contributions. Having a clear list as a reviewer, to check through, ensuring the bare minimum (or even enforcing some aspects, such as checking for sufficient comments) would've led to a better structure, and thereby more of a smooth review process.