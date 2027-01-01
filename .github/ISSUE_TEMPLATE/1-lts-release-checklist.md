---
name: "🚤 New LTS release checklist"
labels: lts-checklist
about: Track work required for a new LTS release
---

# Next LTS release

More information about the release process is available on the [release guide](https://github.com/jenkins-infra/release/blob/master/docs/releases.md).

Release date: [PUT RELEASE DATE HERE]

Previous release checklist: [PUT PREVIOUS RELEASE CHECKLIST ISSUE LINK HERE]

## Release Lead

<!--
The release lead is the person who makes sure that all steps are completed
Not necessarily the person doing all the work

This role should rotate between LTS releases
-->

@<github-username of release lead>

## Prep work

- [ ] LTS baseline discussed and selected in the [Jenkins developers mailing list](https://groups.google.com/g/jenkinsci-dev).
    If the last release of the preceding LTS line is a security release, consider making the matching weekly release the [new LTS baseline](https://groups.google.com/g/jenkinsci-dev/c/ca7Lp0x6Kqs/m/QwHj66hZAgAJ).
    For example, 2.568.3 LTS and 2.580 were security releases and it is simpler to use 2.580 as baseline than 2.576.

- [ ] Create or update the release branches in all the repositories below, e.g. `stable-2.580` with the [init-lts-line](https://github.com/jenkins-infra/release/blob/master/tools/init-lts-line) script or carry out the equivalent steps therein. For more info, refer to [stable](https://github.com/jenkins-infra/release#stable).
  - [ ] [jenkinsci/jenkins](https://github.com/jenkinsci/jenkins)
  - [ ] [jenkinsci/packaging](https://github.com/jenkinsci/packaging)
  - [ ] [jenkinsci/docker](https://github.com/jenkinsci/docker)
  - [ ] [jenkins-infra/release](https://github.com/jenkins-infra/release)

- [ ] Create an helpdesk issue for the backports on repositories [jenkinsci/packaging](https://github.com/jenkinsci/packaging), [jenkinsci/docker](https://github.com/jenkinsci/docker) and [jenkins-infra/release](https://github.com/jenkins-infra/release) as per https://github.com/jenkins-infra/release/blob/master/docs/releases.md#open-a-backporting-pr. (Select "Release backports preparation" in https://github.com/jenkins-infra/helpdesk/issues/new/choose)
  - This issue should be open two weeks before the final LTS release so those backports can be ready one week before the release.

- [ ] Create a pull request to update [bom](https://github.com/jenkinsci/bom) to the weekly version that will be the base of the release line (and strike this out for new point release).
      Assure that the [bom-weekly version number](https://github.com/jenkinsci/bom/blob/master/sample-plugin/pom.xml#L17) is already testing the base of the release line or a version newer than the base of the release line.

- [ ] Review [recent security advisories](https://www.jenkins.io/security/advisories/) for fixes in Jenkins weeklies after the LTS baseline, and ensure there are issues for their backport.

- [ ] Review GitHub issues and pull requests for additional LTS candidates, adding the `lts-candidate` label.  Ensure that all issues are resolved.

- [ ] Send a backporting announcement email to the [jenkinsci-dev](https://groups.google.com/g/jenkinsci-dev) mailing list, using the [default](https://groups.google.com/g/jenkinsci-dev/c/sZY2WXoWLWM) template.
Remember to exchange the LTS version, release date and issue URLs.

- [ ] Update labels for [lts-candidates](https://github.com/jenkinsci/jenkins/issues?q=state%3Aclosed%20label%3Alts-candidate), either add `2.580.1-fixed` and remove `lts-candidate` or add `2.580.1-rejected`, and retain `lts-candidate`.

- [ ] Backport changes, run the [list-issue-commits script](https://github.com/jenkins-infra/release/blob/master/tools/list-issue-commits.sh) to locate commits of interest, some manual work is required to locate them if the issue ID wasn't present at merge time, backport with `git cherry-pick -x $commit`.

- [ ] Open backporting PR with `into-lts` label and summary of changes in description from [lts-candidate-stats script](https://github.com/jenkins-infra/release/blob/master/tools/lts-candidate-stats.sh) and:
  - [ ] the selected [lts-candidates](https://github.com/jenkinsci/jenkins/issues?q=state%3Aclosed%20label%3Alts-candidate)
  - By the Jenkins Infrastructure team:
    - [ ] possible LTS candidates in the [release](https://github.com/jenkins-infra/release/issues?q=is%3Aclosed+label%3Alts-candidate+) repository.
    - [ ] possible LTS candidates in the [packaging](https://github.com/jenkinsci/packaging/issues?q=is%3Aclosed+label%3Alts-candidate) repository.
    - [ ] possible LTS candidates in the [docker controller](https://github.com/jenkinsci/docker/issues?q=is%3Aclosed+label%3Alts-candidate) repository.

- [ ] Open a pull request towards the [acceptance test harness](https://github.com/jenkinsci/acceptance-test-harness) and [plugin compatibility test](https://github.com/jenkinsci/bom) to confirm the incremental produced by the backporting PR doesn't contain regressions.
The [documentation](https://github.com/jenkins-infra/release/blob/master/docs/releases.md#review-tests) explains which profiles you have to modify in your PR.

- [ ] Prepare [LTS changelog](https://www.jenkins.io/changelog-stable/) based on the [style guide](https://github.com/jenkins-infra/jenkins.io/blob/master/content/_data/changelogs/_STYLEGUIDE.adoc) using the [changelog generator](https://github.com/jenkinsci/core-changelog-generator/blob/master/README.md) - This is normally done by the docs team, ask in [gitter](https://app.gitter.im/#/room/#jenkins/docs:matrix.org).

- [ ] Prepare [LTS upgrade guide](https://www.jenkins.io/doc/upgrade-guide/) based on [previous upgrade guides](https://github.com/jenkins-infra/jenkins.io/tree/master/content/_data/upgrades)  - This is normally done by the docs team, ask in [gitter](https://app.gitter.im/#/room/#jenkins/docs:matrix.org).

## RC creation

- [ ] Merge backporting PR in [`jenkinci/jenkins`](https://github.com/jenkinsci/jenkins) using a merge commit (and do not squash).

- [ ] Retrieve the URL for the RC from the commit status (Jenkins Incrementals Publisher / Incrementals) of the last build on the stable branch (requires a passing build). Visit the `jenkins-war` URL and copy the URL of the war file, which would be something like https://repo.jenkins-ci.org/incrementals/org/jenkins-ci/main/jenkins-war/2.580.1-rc32701.b_06d9cef554c/jenkins-war-2.580.1-rc32701.b_06d9cef554c.war. If the incrementals are broken you can deploy a build from your own machine with `mvn -e clean deploy -DskipTests=true`.

- [ ] Publish a pre-release [Github release](https://github.com/jenkinsci/jenkins/releases), e.g. [sample](https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.580.1-rc) currently we don't have a changelog for RCs.

- [ ] Confirm the automatic announcement has been sent to the [jenkinsci-dev](https://groups.google.com/g/jenkinsci-dev) mailing list and [community forums](https://community.jenkins.io/c/blog/23). If the automatic announcement is not sent, compose and send the announcement yourself.

- [ ] Check with security team that no security update is planned.  If a security update is planned, revise the checklist after the public pre-announcement to the [jenkinsci-advisories mailing list](https://groups.google.com/g/jenkinsci-advisories).

- [ ] For a new LTS baseline's ".1" release, if there were [recent security advisories](https://www.jenkins.io/security/advisories/) for fixes in Jenkins weeklies after the LTS baseline that had to be backported:
  - [ ] Update those advisories to mention the new 2.xxx.1 LTS release as an additional fix version ([example](https://github.com/jenkins-infra/jenkins.io/pull/7036))
  - [ ] Update [warnings metadata](https://github.com/jenkins-infra/update-center2/blob/master/resources/warnings.json) to exclude the ".1" release ([example](https://github.com/jenkins-infra/update-center2/pull/761))
  - [ ] Inform the Jenkins security team about the need to update CVE metadata to exclude the new LTS line from affected version ranges.

## LTS release

- [ ] Check with the Jenkins Infrastructure team that backports on repositories [jenkinsci/packaging](https://github.com/jenkinsci/packaging), [jenkinsci/docker](https://github.com/jenkinsci/docker) and [jenkins-infra/release](https://github.com/jenkins-infra/release) are completed, up to date and merged.
  - A message two or three days prior to the release in the Matrix channel `#jenkins-infra` mentioning this issue and the backports preparation helpdesk issue is enough.

- [ ] Ensure `JENKINS_VERSION` is updated to the proper version in the packaging profile: https://github.com/jenkins-infra/release/blob/stable-2.xxx/profile.d/stable

- [ ] Publish changelog (one day prior to the release in case of a security update).

- [ ] Announce the start of the LTS release process in the [#jenkins-release:matrix.org](https://matrix.to/#/#jenkins-release:matrix.org) channel.

- [ ] Trigger https://release.ci.jenkins.io/job/infra-agents-health/job/master to check that agents can be provisioned without issue and notify the Jenkins Infrastructure team if it's not passing

- [ ] If this is the **first** release of a new LTS line (otherwise you can ignore this bullet), we have two pipelines which will fail on their first run on the `stable-xxx` branches. You have to run them both, only once for their first build (so they can parse their parameters) and cancel them after a few seconds (the button "Build" of the branch page should then change to "Build with Parameters" after reloading the page):
  - [ ] "Child" pipeline [https://release.ci.jenkins.io/job/core/job/release/](https://release.ci.jenkins.io/job/core/job/release/) on its `stable-xxx` branch.
  - [ ] "Child" pipeline [https://release.ci.jenkins.io/job/core/job/package/](https://release.ci.jenkins.io/job/core/job/package/) on its `stable-xxx` branch.

- [ ] Launch the "Parent" job ("Stable" -> "Release") on [release.ci.jenkins.io/job/core/job/stable/job/release/](https://release.ci.jenkins.io/job/core/job/stable/job/release/) if no security release for Jenkins is planned.
  - [ ] The first "child" pipeline ("Core" -> "Core Release") triggered by the "parent" expects a human review and approval. Please check its "Plan" stage carefully (you can compare with previous stable line build) and use the approval to start the release build.
  - [ ] The second "child" pipeline (("Core" -> "Core Package") will also require a human approval once the "Core Release" is finished, as it's started automatically by the "Parent" pipeline.
  - Note: if the "Parent" pipeline has not been used or failed, please ask for help in the `jenkinsci/release` channel
- [ ] Wait for successful job completion (release: ~3 to 4 hours, packaging ~30 minutes).

- [ ] Check [LTS changelog](https://www.jenkins.io/changelog-stable/) is visible on the downloads site.

- [ ] Publish [GitHub release](https://github.com/jenkinsci/jenkins/releases) pointing to LTS changelog, [sample](https://github.com/jenkinsci/jenkins/releases/tag/jenkins-2.580.1).

- [ ] Confirm that all Packages are available on the [Datadog page](https://p.datadoghq.com/sb/0Igb9a-e6849e5e019250ef5aaea3589297fe8b).

- [ ] Confirm the [Debian installer acceptance test](https://ci.jenkins.io/job/Infra/job/acceptance-tests/job/install-lts-debian-package/) is passing.
  For good measures, check the console log to confirm that the correct release package was used (e.g. search for `2.580`. If not, launch tests again).

- [ ] Confirm the [Red Hat installer acceptance test](https://ci.jenkins.io/job/Infra/job/acceptance-tests/job/install-lts-redhat-rpm/) is passing.
  For good measures, check the console log to confirm that the correct release package was used (e.g. search for `2.580`. If not, launch tests again).

- [ ] Create pull request to update the `jenkins.version` in the most recent release profile in [plugin BOM](https://github.com/jenkinsci/bom) to the newly released version.
  Refer to [first step before the release](https://github.com/jenkinsci/bom/pull/3374) and [second step after the release](https://github.com/jenkinsci/bom/pull/3447) for examples

- [ ] Create a tag for the new Docker image revision in the [docker](https://github.com/jenkinsci/docker/) repository, matching the released Jenkins version and revision (e.g. `2.592.1-1`).

- [ ] Check that all agents are available and running properly in https://trusted.ci.jenkins.io/job/acceptance-tests-check-agent-availability
  -  Ask Jenkins infra team to confirm availability if you don't have access to this job

- [ ] If https://trusted.ci.jenkins.io/job/Containers/job/Controller job is disabled:
  - [ ] Confirm with the Jenkins Infrastructure team that it can be enabled with a message in #jenkins-infra
  - [ ] Enable it
  - [ ] Trigger a scan repository and watch for triggered jobs (cancel those of old tags if any)
  - [ ] As soon as the tag build is started, disable the job again
  - [ ] Wait for the build completion

- [ ] Confirm that the images are available at [Docker hub](https://hub.docker.com/r/jenkins/jenkins/tags).

- [ ] Publish docker controller [GitHub release](https://github.com/jenkinsci/docker/releases).

- [ ] Merge the PR generated by the `jenkins-dependency-updater` bot in the [jenkinsci/helm-charts](https://github.com/jenkinsci/helm-charts) repository.

- [ ] Create a [helpdesk](https://github.com/jenkins-infra/helpdesk/issues) ticket to update `ci.jenkins.io`, `trusted.ci`, `cert.ci` and `release.ci` to the new LTS release, [example](https://github.com/jenkins-infra/helpdesk/issues/3561).

- [ ] Send email asking for the next release lead, [example](https://groups.google.com/g/jenkinsci-dev/c/FrUnLUXdArg/m/BfXf5INlBwAJ), dates for the next one can be found on the [Jenkins calendar](https://www.jenkins.io/events/).
