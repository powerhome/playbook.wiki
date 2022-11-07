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