# Playbook Release Process Step by Step

1. Merge all Branches needed for this week’s release.
2. Open Terminal & Go to your Playbook repo , git checkout to the release branch.
3. Check if you need to rebase the release from Master or need to pull down anything new.
4. Check the changelog to see if all merged branches are listed if not you can add changes & commit
5. Once that is all set and done run these commands in your terminal
```
make shell
rake app:pb_release:version
```
5. You will be prompted to update playbook enter `y`  in your terminal 
6. You will then be prompted to enter the version number that you are updating too. Enter your version number `x.x.x` in the terminal
7. Your
	* package.json
	* gemfile.lock
Should have updated
8. In the Playbook directory also update the  `version.rb`  file to the latest release version.
9. Once all 3 files are updated run 
```
make install
git add .
git commit -m "vx.xx.x"
git push 
```
10. Go to Github and create a New PR to Merge the release into the Master branch and Title it with the version Number `x.x.x`
11. Squash & Merge the PR into Master
12. In your Terminal go to the master branch on Playbook
```
git checkout master
git pull
```
13. Build the playbook gem 
`gem build playbook_ui.gemspec`

---
Before Publishing to NPM or Ruby Gems, test the page locally. 
Verify that the All rails page and the All react page of playbook are both working as intented, error-free.
---

14. Push the gem to Ruby Gems (be sure you are logged in to rubygems)
Replace `x.x.x` with the version number you are releasing
`gem push playbook_ui-x.x.x.gem`
15. Delete the built gem from the directory
`rm -rf playbook_ui-x.x.x.gem`
16. Publish to NPM (be sure you are logged into NPM)
`npm publish`
17. Create a tag
`git tag -a x.x.x -m "see changelog"`
18. Push the tag up
`git push origin x.x.x`
19. Go to Github and draft a new release X.X.X and Link the Changelog in the description
20. Publish the release
21. Setup next release in your termiinal
`git checkout -b vx.x.x`
22. Create and unreleased section in the change log if it doesn’t exist already
```
git add .
git commit -m "Added unreleased section for x.x.x"
git push
```

23. Go to Github and change the default branch to be the new branch you just created
24. Manually remove the old version branch
25. Message the Advocates Room and Dev Discuss With a link to the release that points to the changelog







