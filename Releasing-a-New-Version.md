Playbook has a rake task to make releasing easier.

## Update Playbook's Version

```sh
make shell
rake app:pb_release:version
```

Provide the version you would like. After you have run this commit your changes and create a PR to merge to master.

---

## Releasing New Version

Before running this confirm you are on *master*, that you have increased the version, and your version PR has been merged to *master*. Once *master* is ready, pull the latest and run the following commands:

```sh
make shell
rake app:pb_release:push
```

After this is complete be sure and add a more detailed description of the release  https://github.com/powerhome/playbook/releases
