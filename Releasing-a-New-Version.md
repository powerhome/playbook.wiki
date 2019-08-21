Playbook has a rake task to make releasing easier.

If you are not an owner of the [`playbook_ui` gem](https://rubygems.org/gems/playbook_ui) and [`playbook_ui` package](https://www.npmjs.com/package/playbook_ui), then first ask a member of the UX to add you. You must have/create a free rubygems.org and npmjs.com account first.

## Update Playbook's Version

```rb
make shell
rake app:pb_release:version
```

Provide the version you would like. After you have run this commit your changes and create a PR to merge to master.

---

## Releasing New Version

Before running this confirm you are on `master`, that you have increased the version, and your version PR has been merged to `master`. Once your PR is merged, checkout the `master` branch and pull in your changes. Next, run the following:

```rb
make shell
rake app:pb_release:push
```

After this is complete be sure and add a more detailed description of the release  https://github.com/powerhome/playbook/releases
