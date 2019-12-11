Playbook has a rake task to make releasing easier.

If you are not an owner of the [`playbook_ui` gem](https://rubygems.org/gems/playbook_ui) and [`playbook-ui` package](https://www.npmjs.com/package/playbook-ui), then first ask a member of the UX to add you. You must have/create a free rubygems.org and npmjs.com account first.

## Update Playbook's Version

```rb
make shell
rake app:pb_release:version
```

![](https://d2y84jyh761mlc.cloudfront.net/items/233u2D23220W2W0W0k2s/Screen%20Shot%202019-12-11%20at%202.28.13%20PM.png)

### Determining the version

Playbook will adhere as closely as possible to the [Semantic Versioning Guidlines](https://semver.org/#semantic-versioning-specification-semver) when creating new release versions. 

**It is important that the contributor responsible for creating the release gathers information from `CHANGELOG.md` in order to determine the type of release to be made: `minor`, `major`, `patch`, `pre` or `rc`**

- [`major`](https://semver.org/#spec-item-8) **2**.0.0 - ***Non-backwards compatible** updates to kits, major architectural changes or redesigns
- [`minor`](https://semver.org/#spec-item-7) 1.**1**.0 - New kits, updates to kit props, display or logic that are ***backwards compatible**
- [`patch`](https://semver.org/#spec-item-6) 2.0.**1** - **backwards compatible** bug fixes
- [`pre` || `rc`](https://semver.org/#spec-item-9) - Pre-release versions not for production used for testing functionality

After you have made your selection, please commit your changes and create a PR to merge to master.

---

## Releasing New Version

### Pre-requisites

1. You must be a NPM contributor for [playbook-ui](https://rubygems.org/gems/playbook_ui)
1. You must be a Ruby Gems contributor for [playbook_ui](https://rubygems.org/gems/playbook_ui)

### Pushing the Release

Before running this confirm you are on `master`, that you have increased the version, and your version PR has been merged to `master`. Once your PR is merged, checkout the `master` branch and pull in your changes. Next, run the following:

```rb
make shell
rake app:pb_release:push
```

After this is complete be sure and add a more detailed description of the release  https://github.com/powerhome/playbook/releases
