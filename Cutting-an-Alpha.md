"Cutting an Alpha" is the process of creating an alpha release of Playbook so you can test changes in another project. Most likely, you would test an alpha in Nitro.

Releasing an alpha version of Playbook is just like a normal release, but with some minor differences described below:

- No tag is created in Github.
- Version numbers include the word "pre" and "alpha" to indicate their intent.
- Testing is typically hyper-focused on a single problem or kit



## **You will need**
* An account on https://rubygems.org/ with access to our gems repo. Jason Cypret can give you access.
* Also with https://www.npmjs.com/ with access that Jason can also provide.

# **Steps**

1. Run the same scripts from [the release guide](https://github.com/powerhome/playbook/wiki/Release-Team-Guide#playbook-release-process-step-by-step) except ensure your version contains the keyword `pre` and `alpha` like so:

    ```
    bin/rails pb_release:version
    ```

    <img width="1051" alt="184703335-8763dce8-d968-4534-8563-dbe3fdcc6d36" src="https://user-images.githubusercontent.com/2293844/186515113-ec957934-226c-493f-9945-e05092af4c90.png">
  <br/><br/>
    As you can see above, the release script will auto-detect the alpha version if it contains `pre.alpha`. It also correctly version the `package.json` version for NPM, so you do not need to do anything manual!

<br/>

2. When you run `bin/rails pb_release:push`, the script will again auto-detect the alpha version and apply the `--tag alpha` for npmjs.com. No manual edits needed!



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