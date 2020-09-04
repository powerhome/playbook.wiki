Playbook has a rake task to make releasing easier.

If you are not an owner of the [`playbook_ui` gem](https://rubygems.org/gems/playbook_ui) and [`playbook-ui` package](https://www.npmjs.com/package/playbook-ui), then first ask a member of the UX to add you. You must have/create a free rubygems.org and npmjs.com account first.

### Cadence
Playbook releases operate on a weekly release schedule. We will cut a new release every Thursday. If we do not have enough to make an impactful release, we may defer until we have a more substantial version. We may also skip a release during a holiday week. We will cut any critical patches as needed.

### Release Team
The releases are handled by these people: @jasoncypret @thestephenmarshall @jasperfurniss @kre8sions. The responsibility will rotate each week.

---

## Update Playbook's Version

```rb
bin/rails app:pb_release:version
```

![](https://d2y84jyh761mlc.cloudfront.net/items/233u2D23220W2W0W0k2s/Screen%20Shot%202019-12-11%20at%202.28.13%20PM.png)

### Determining the version

Playbook will adhere as closely as possible to the [Semantic Versioning Guidlines](https://semver.org/#semantic-versioning-specification-semver) when creating new release versions. 

**It is important that the contributor responsible for creating the release gathers information from `CHANGELOG.md` in order to determine the type of release to be made: `minor`, `major`, `patch`, `pre` or `rc`**

- [`major`](https://semver.org/#spec-item-8) **2**.0.0 - ***Non-backwards compatible** updates to kits, major architectural changes or redesigns
- [`minor`](https://semver.org/#spec-item-7) 1.**1**.0 - New kits, updates to kit props, display or logic that are ***backwards compatible**
- [`patch`](https://semver.org/#spec-item-6) 2.0.**1** - **backwards compatible** bug fixes
- [`pre` || `rc`](https://semver.org/#spec-item-9) - Pre-release versions not for production used for testing functionality

After you have made your selection, please commit your changes and create a PR to merge the release branch to `master`.

---

## Releasing New Version

### Pre-requisites

1. You must be a NPM contributor for [playbook-ui](https://rubygems.org/gems/playbook_ui)
2. You must be a Ruby Gems contributor for [playbook_ui](https://rubygems.org/gems/playbook_ui)

### Pushing the Release


The release team will be responsible for finalizing the changelog and determining if the release is major, minor, or a patch. Once the release branch has been merged to  `master` the release can be generated.

Before running this confirm you are on `master`, that you have increased the version, and your version PR has been merged to `master`. **Make sure the "Unreleased" section is renamed to the correct version in the changelog**. Once your PR is merged, checkout the `master` branch and pull in your changes. 

## Using the Changelog Generator
Next, run the changelog generator to generate the changelog. 
Docs for the library are here: https://github.com/github-changelog-generator/github-changelog-generator

These commands are still up for discussion as far as how to run them and the exact flags still need fleshing out before we solidify them for documentation:
`bin/bundle exec github_changelog_generator` For now.. that will get you running. Alternatively you can add the --since-tag 6.0.1 to limit your changes. (This is now added in the config file of Playbook, but will need to be added to our script to be updated automatically) Finally, you can add a github token and flag it with --token XXXXXXXXXyour-40-character-token-hereXXXXXXXXXXX to get past any rate limit issues. Click me to be redirected and generate said token please.

Generate token: [Click me to be redirected and generate said token please.](https://github.com/settings/tokens/new?description=GitHub%20Changelog%20Generator%20token)

Next, run the following:

*Note:* you may have to run this command before

```rb
make shell
```

And then run:

```rb
bin/rails app:pb_release:push
```

After this is complete be sure and add a more detailed description of the release https://github.com/powerhome/playbook/releases as well as the changelog.

---

## Post-Release
*  Create a branch in Nitro and update the Version of Playbook.
*  Submit a PR for that branch. 
*  When that goes green, add the Milano tag for testing purposes. 
*  Create a new branch for Playbook
*  Go to the branch settings and point all PRs to that new release branch you made
*  Update the branch protection rules for the new branch you made


Once the release is published the release team will setup the next milestone and point the base branch to the next release branch. This will insure all new PR’s are pointed to the correct release, and allow for easy tagging to the [release milestones](https://github.com/powerhome/playbook/milestones).

