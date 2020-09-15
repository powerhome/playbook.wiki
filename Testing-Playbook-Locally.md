The best way to test is to request an alpha version to be created for you from your branch. Reach out to the release team on your PR to set this up. This can take some time, so here are some additional options for you.

#### Testing Rails Kits locally

If you want to quickly test your changes you can do so by modifying some files within your Rails application. This is Gemfile surgery so make sure you do not push up these modifications to GitHub.

1. Open the `your.gemspec` or `Gemfile`
2. Remove or comment out `s.add_dependency "playbook_ui", "x.x.x"` (depending on setup)
3. Open the `Gemfile` located in the same folder.
4. Add a local version of the gem on the last line of the gem list `gem "playbook_ui", path: "your/local/path/to/playbook"`
5. Run your installer

Another more hacky solution is to edit the playbook version right in your installed vendor folder.

#### Testing React Kits locally

1.  Inside of your Playbook repository, run `yarn link`. 
2.  Inside of the directory you want to test with playbook, run `yarn link playbook-ui`.
3.  Run `yarn hmr` in your directory you want to test with playbook, and hard refresh (command + shift + R) your browser.
4.  Test all the things!
5.  When finished, inside of the directory you want to test with playbook, run `yarn unlink playbook-ui`.
6.  Inside of your Playbook repository, run `yarn unlink`. 

Keep in mind: Styles are brought in from playbook through the rails gem, so you will not be able to test scss updates with yarn linking.