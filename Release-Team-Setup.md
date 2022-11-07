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