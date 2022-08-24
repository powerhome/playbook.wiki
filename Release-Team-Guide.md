# Getting Started 

1. You must be an NPM contributor for [playbook-ui](https://rubygems.org/gems/playbook_ui)
```sh
npm owner add username playbook-ui
```
2. You must be a Ruby Gems contributor for [playbook_ui](https://rubygems.org/gems/playbook_ui)
```sh
gem owner playbook_ui -a username
```
3. You need a token for the Changelog Generator: [Click me to be redirected and generate said token please.](https://github.com/settings/tokens/new?description=GitHub%20Changelog%20Generator%20token)
4. Add the token to your `.bashrc`, `.zshrc` etc. `export CHANGELOG_GITHUB_TOKEN="$TOKEN_HERE"`
5. Restart your CLI or `source ~/.zshrc` (.bashrc, etc)

If you are not an owner of the [`playbook_ui` gem](https://rubygems.org/gems/playbook_ui) and [`playbook-ui` package](https://www.npmjs.com/package/playbook-ui), then first ask a member of the UX to add you. You must have/create a free rubygems.org and npmjs.com account first.

---

### Release Manager’s Responsibility
If it is your week to release it will be **your responsibility** to **communicate with all PR authors**, and orchestrate testing throughout the week. Also merging branches is up to you. So if someone else approves a PR they will not merge it. It will be **up to you to merge it when you are ready**. If a PR is missing labels or things from the checklist you **will be the one to communicate** that. 

### Managing Milestones & Large Updates
A lot goes into making a release. So set yourself up for success. We have a strict cap for the release which is no more than **15 PRs**. Use your best judgment. If several of those PRs are larger perhaps it’s **best to cap it earlier**. If a PR updates many kits or updates many system files, consider making a stand-alone release for it and milestone that reflects the theme. If you notice you are going to encounter a large release **get support**. Your teammates **can help you approve PRs** and provide any additional support needed. All you need to do is ask. **Merge as early as possible** to avoid last-minute work on Thursday.

### Testing & Labels
You should make sure the PR is visually tested as well as code review. Use Milano to manage this. We have 20 environments available, but the best way to check if something is available is through [the Milano interface](https://milano.powerapp.cloud/repositories/powerhome/playbook). Make sure the labels are correct. PR authors might select the wrong label or misunderstand its usage. If you make a label change do let the author know.

### Breaking Changes
Breaking changes are the things that cause the most problems & errors with the release. First, if you are unsure about whether a PR is breaking reach out to your teammates. Any deletion or rename of a prop is a breaking change unless it’s made backward compatible. Changes to prop types are also breaking. Changes to enum values can also be breaking depending on the use cases. Another clue for breaking changes are updates to tests. If a PR includes a breaking change we need to treat it will considerable scrutiny. If possible help make the PR backward compatible and add comments about depreciation. The most ideal path is to first make changes backward compatible and flag for depreciation. We can then plan a future sprint to deprecate as well as handle any updates that need to be made in our sister apps. 

### Nitro & CI
For CI-related problems please make sure you update the spreadsheet so we can keep track of delays for Playbook in Nitro.

---

# Playbook Release Process Step by Step

1. Read all the steps below at least once before doing anything and **DO NOT USE THIS AS AN ALPHA RELEASE GUIDE**! 
[Visit this page for information on cutting an alpha release](https://github.com/powerhome/playbook/wiki/Cutting-an-Alpha). 
2. Merge all approved PRs assigned to the release milestone into the `master` branch.
   - Double check [master's commit history](https://github.com/powerhome/playbook/commits/master)
   - Confirm that you see all the PRs you merged for this week's release
3. Checkout the master branch locally and `git pull` those new changes.
4. Spin up a local server and double-check that the newly merged code is present and behaving as expected.  
   - Use the `/kits` route to scroll through every kit
   - Check your browser's dev tools console for Javascript errors related to newly merged code
   - Switch to dark mode and confirm everything looks as expected.
5. You'll need to locally up-version Playbook before publishing new RubyGem and NPM packages.  Run the following command in your local master branch from the `playbook` directory:
```rb
cd playbook
bin/rails pb_release:version
```
![](https://d2y84jyh761mlc.cloudfront.net/items/233u2D23220W2W0W0k2s/Screen%20Shot%202019-12-11%20at%202.28.13%20PM.png)

6. Follow the command prompts in the terminal
7. Be sure and enter your version number format like this `x.x.x` in the terminal.
8. Your `package.json`, `version.rb`, and `Gemfile.lock` files should have updated.
9. Change back into the root directory (`cd ../`) and run `./setup.sh`.
10. Run the [changelog generator](https://github.com/github-changelog-generator/github-changelog-generator) to generate the changelog. _If you run into any issues with the generator, notify someone on the UX Engineering group right away._
```rb
cd playbook
bin/rails changelog
```
10. You should now see all of the categorized changes from the PRs you just merged into `master` and pulled down locally. Remove Runway ID’s and post an image of the readme preview inside of connect to get some 👀 on it as an engineering team.
11. Test your release branch again locally. This is your last chance to make changes/fix problematic code without having to cut a patch release!
12. If everything looks good push the new release. (This publishes to NPM and Ruby Gems.)
```rb
bin/rails pb_release:push
```
13. **Don't forget this step!** Once tested, commit your changes (updated `CHANGELOG` and up-versioned `package.json`, `Gemfile.lock`, and `version.rb`) and push them up to remote `master`.
14. You MUST run the setup install from the main README after releasing. The release script removes files that are needed for the production website to run.

Congrats! You just updated Playbook to the latest version! 🎉

### Using the Dry Run Feature (optional)

The release script supports "dry run" mode by simply adding `-- -d` to the end of the command listed above:
```
bin/rails pb_release:push -- -d
```

This feature also works for `pb_release:version` and is provided so that you may test the release script output before committing or publishing anything to the internet.

#### What Does it Do Differently?

- It does not create a release tag in Github
- It does not push gems to rubygems.org
- It does not publish NPM packages to npmjs.com
- It does not cleanup any resulting `.tar.gz` or `.gem` files

You can inspect and unpack the output and do whatever you need to with these when you use the `-- -d` "dry run" mode flag.

### Update Nitro to the latest version of Playbook

1. **Note: Anything that requires Nitro testing should be done before merging to playbook master.** 
2. Go to the `nitro-web` repo locally. Pull the latest from the master branch.
3. Create a new branch with the release as your branch name. ie `playbook/10.11.0`
4. Within Nitro components > nitro_theme change `package.json` and `nitro_theme.gemspec` to use the release version of Playbook.
5. Now run these commands in the root directory `./upgrade_playbook_ui -v 10.11.0`
6. Run `git diff` to verify the version changes. You should expect to see between around 100 changed files (90+ gemfile.lock's and 1 yarn.lock).
7. Now you can `add`, `commit`, and push up these changes to a remote branch.
8. Open a PR, [reference an older PR for formatting](https://github.com/powerhome/nitro-web/pull/16997), and add the `Milano` tag to create a test deployment.
9. Name the PR starting with the [NUXE-1223] the number of your testing story so your PR shows up in flight control.
10. Wait for the PR to clear CI.
    - If there is an issue, try merging master.
10. Announce in Playbook that the release is live and the PR is in Nitro testing.


#power/ux-team/docs/tutorials