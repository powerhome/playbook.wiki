If you want to quickly test your changes you can do so by modifying some files within Nitro. This is Gemfile surgery so make sure you do not push up these modifications to GitHub.

1. Open the `nitro_theme.gemspec` located in `components/nitro_theme/`.
2. Remove or comment out `s.add_dependency "playbook_ui", "x.x.x"`
3. Open the `Gemfile` located in the same folder.
4. Add a local version of the gem on the last line of the gem list `gem "playbook_ui", path: "your/local/path/to/playbook"`
5. Run `./install.sh` within Nitro root.