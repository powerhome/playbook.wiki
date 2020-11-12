### Overview
Playbook releases operate on a weekly release schedule. We will cut a new release every Thursday. If we do not have enough to make an impactful release, we may defer until we have a more substantial version. We may also skip a release during a holiday week. We will cut any critical patches as needed.

### Release Team
The releases are handled by these people: @jasoncypret @thestephenmarshall @jasperfurniss @kre8sions @bh247484 & @coleerikson. The responsibility will rotate each week.

### Release Size Cap
We have a general release cap at 15 PR’s so the release team can more easily publish a good, well-tested release for everyone. If the release already at capacity someone from the release team may contact you about tagging for a future release. If your PR spans many kits and files the release team may decide to release your PR stand alone. Again this is to keep the quality of the release at a high standard.

### Targeting a Release
When submitting a PR you should select a release you would like to target. This will let the release team know your intent. If it can’t be included in that release you will be contacted with a new target release.

### Subscribe for updates
If you want to get notified about releases you can subscribe to this project to get notified when a new release Tag is created. You can also subscribe on [RubyGems.org](https://rubygems.org/gems/playbook_ui) or [npm](https://www.npmjs.com/package/playbook-ui).

### Testing your kits in your app
You have a couple of options available to you if you want to test a kit. You can try to symlink to your local or change your `package.json` & `Gemfile` paths to point to a path on your local machine. Depending on your environment setup this might not work. The best way to test is to request an alpha version to be created for you from your branch. Reach out to the release team on your PR to set this up. For more information [see this page](https://github.com/powerhome/playbook/wiki/Testing-Playbook-Locally).

### Release branches
We create a release branch for every release in Playbook. You will notice the base will be automatically set to the next release branch. Merging to master is disabled. Master represents the latest published version pf Playbook. Also, `master` gets automatically deployed to http://playbook.powerapp.cloud.


Playbook will adhere as closely as possible to the [Semantic Versioning Guidlines](https://semver.org/#semantic-versioning-specification-semver) when creating new release versions. 

It is important that the contributor responsible for creating the release gathers information from `CHANGELOG.md` in order to determine the type of release to be made: `minor`, `major`, `patch`, `pre` 

- [`major`](https://semver.org/#spec-item-8) **2**.0.0 - ***Non-backwards compatible** updates to kits, major architectural changes or redesigns
- [`minor`](https://semver.org/#spec-item-7) 1.**1**.0 - New kits, updates to kit props, display or logic that are ***backwards compatible**
- [`patch`](https://semver.org/#spec-item-6) 2.0.**1** - **backwards compatible** bug fixes
- [`pre`](https://semver.org/#spec-item-9) - Pre-release versions not for production used for testing functionality


***

For more information about "how" to create a Playbook release, see the [Playbook Release Process Step by Step](https://github.com/powerhome/playbook/wiki/Release-Team-Guide#playbook-release-process-step-by-step) guide.
