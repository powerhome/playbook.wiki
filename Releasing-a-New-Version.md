Playbook has a rake task to make releasing easier.

If you are not an owner of the [`playbook_ui` gem](https://rubygems.org/gems/playbook_ui) and [`playbook-ui` package](https://www.npmjs.com/package/playbook-ui), then first ask a member of the UX to add you. You must have/create a free rubygems.org and npmjs.com account first.

## Update Playbook's Version

```rb
make shell
rake app:pb_release:version
```

### Determining the version

Playbook will adhere as closely as possible to the [Semantic Versioning Guidlines](https://semver.org/#semantic-versioning-specification-semver) when creating new release versions. 

**It is important that the contributor responsible for creating the release to ensure they gather information from `CHANGELOG.md` in order to determine the type of release to be made: `minor`, `major`, `patch`, `pre` or `rc`**

##### TODO: Add screenshot here

After you have made your selection, please commit your changes and create a PR to merge to master.

---

## Releasing New Version

Before running this confirm you are on `master`, that you have increased the version, and your version PR has been merged to `master`. Once your PR is merged, checkout the `master` branch and pull in your changes. Next, run the following:

```rb
make shell
rake app:pb_release:push
```

After this is complete be sure and add a more detailed description of the release  https://github.com/powerhome/playbook/releases
