```diff
- WARNING! Playbook 2.8.x is dependent on Nitro PR #12193
```

#### Details:
Playbook 2.8.x is dependent on Nitro Webpacker Upgrade in [PR #12193](https://github.com/powerhome/nitro-web/pull/12193)

---

# Playbook Integration Guide

## Update Playbook Version
Update playbook to latest stable version in [nitro_theme.gemspec](https://github.com/powerhome/nitro-web/blob/master/components/nitro_theme/nitro_theme.gemspec)

```ruby
# components/nitro_theme/nitro_theme.gemspec

s.add_dependency "playbook_ui", "2.8.3"
```

## Add Playbook Kit Styles
Check to be sure the styles for the needed Playbook kits are imported into NitroTheme [application.scss](https://github.com/powerhome/nitro-web/blob/master/components/nitro_theme/app/assets/stylesheets/nitro_theme/application.scss)

```scss
/* components/nitro_theme/app/assets/stylesheets/nitro_theme/application.scss */

@import "tokens/spacing";
@import "pb_caption/caption";
@import "pb_vertical_nav/vertical_nav";
@import "pb_card/card";
@import "pb_button/button";
@import "pb_dashboard_value/dashboard_value";
```

## Bundle All Nitro Components
Bundle all nitro components so the change in Nitro Theme is recognized

```bash
$ components/do.sh bundle
```

## Add Playbook Helpers to Nitro Component
Within your Nitro Component, add the following lines to the `application_controller.rb`

These lines give your component access to use Playbook Helpers such as `pb_rails()` which renders the Playbook kit, as well as the ability to find kit partials within the Playbook gem.

```ruby
# components/YOUR_COMPONENT_NAME/app/controllers/application_controller.rb

helper Playbook::PbKitHelper
append_view_path Playbook::Engine.root + "app/pb_kits/playbook"
```


## Add a test Playbook Kit
In your nitro component, in a view add a test kit to make sure Playbook is integrated correctly.

```erb
# components/YOUR_COMPONENT_NAME/app/views/index.html

<%= pb_rails("title", props: { text: "HELLO!!!!" }) %>
```