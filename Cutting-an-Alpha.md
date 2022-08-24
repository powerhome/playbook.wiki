"Cutting an Alpha" is the process of creating an alpha release of Playbook so you can test changes in another project. Most likely, you would test an alpha in Nitro.

Releasing an alpha version of Playbook is just like a normal release, but with some minor differences described below:

- No tag is created in Github.
- Version numbers include the word "pre" and "alpha" to indicate their intent.
- Testing is typically hyper-focused on a single problem or kit



## **You will need**
* An account on https://rubygems.org/ with access to our gems repo. Jason Cypret can give you access.
* Also with https://www.npmjs.com/ with access that Jason can also provide.

# **Steps**
These steps are in [pb_release.rake](https://github.com/powerhome/playbook/blob/v7.2.0/lib/tasks/pb_release.rake). There they are for product release. The steps below modify those steps slightly so you can cut an alpha release.

* Go to the root directory of Playbook
* Change `package.json` & `version.rb` version of playbook to an unused version #
  * package.json - `"version": "6.8.2-alpha1"`
  * version.rb - `VERSION = "6.8.2.pre.alpha1"`
* Run `./setup.sh` from the root directory - this updates the lock files

### Rails Changes
If you made changes to Ruby/Rails - - - - -

* Go to the Playbook directory (From `/playbook`)
* Then go to `pb_release.rake`, here we'll copy some commands and run them in the terminal.
  * Run `gem build playbook_ui.gemspec` in your terminal. This will create a gem file in your root.
    * Copy that filename, it should look something like this `playbook_ui-6.8.2.pre.alpha1.gem`
  * Run `gem push playbook_ui-6.8.2.pre.alpha1.gem`, it will prompt you to login.
    * This will push that version to https://rubygems.org/ so you can access it from another project.

### Javascript Changes
If you made changes to Javascript - - - - -

* Go to the Playbook directory (From `/playbook`)
* Run `yarn release` in the terminal. (Generates distribution files)
* `npm pack` (Pack up everything for the package.)
* And run `npm publish playbook-ui-#{version}.tgz --tag alpha` but change version. (ie `playbook-ui-7.1.0-pre-alpha1` - which publishes to NPM)
  * Using the `--tag alpha` tag prevents the alpha from becoming the new default version used when someone runs `npm install`/`yarn add playbook-ui`
* Then clean up with `rm -rf playbook-ui-*.tgz`

### Using the Alpha in Nitro
* Within Nitro `components > nitro_theme` change `package.json` and `nitro_theme.gemspec` to use your versions you just created.
* Then run the `bundle update --conservative playbook_ui` in your terminal from the current directory and the umbrella directory of Nitro
  * This installs dependencies.
* Run `yarn` in the umbrella directory
* Then, from the same directory, run `./bin/cobra exec --no-interactive --ruby --dependents nitro_theme "bundle update --conservative playbook_ui"`
  * Installs dependencies in sub-components.

### Congrats! 🎉
Your local Nitro repo should be running the alpha version of your Playbook changes.

### Resources
* NPM Versions - https://www.npmjs.com/package/playbook-ui
* RubyGems Versions - https://rubygems.org/gems/playbook_ui/versions/