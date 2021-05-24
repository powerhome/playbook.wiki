# Playbook Integration Guide

If you are looking to create a Runway Ticket to cover Ninja testing in Nitro, [look here](https://github.com/powerhome/playbook/wiki/How-to-Create-a-Nitro-Runway-Ticket-for-Playbook-Testing)!

## Update Playbook Version
> Note: Playbook should only be added to Nitro through NitroTheme. This way we will only have to update the version in one place.

Update playbook to latest stable version in [nitro_theme.gemspec](https://github.com/powerhome/nitro-web/blob/master/components/nitro_theme/nitro_theme.gemspec)

```ruby
# components/nitro_theme/nitro_theme.gemspec

s.add_dependency "playbook_ui", "2.9.5"
```

## Add Playbook Kit Styles
Check to be sure the styles for Playbook kits are imported into NitroTheme [application.scss](https://github.com/powerhome/nitro-web/blob/master/components/nitro_theme/app/assets/stylesheets/nitro_theme/application.scss)

```scss
/* components/nitro_theme/app/assets/stylesheets/nitro_theme/application.scss */

@import "playbook";
```

## Bundle All Nitro Components
Bundle all nitro components so the change in Nitro Theme is recognized

```bash
bundle && ./bin/cobra exec --ruby 'bundle'
```

_In case the above command does not work, you can alternatively run this command to synchronously update all of the Nitro components:_

```bash
for c in `./bin/cobra ls --ruby`; do (cd "components/$c"; bundle); done
```

## Add Playbook Helpers to Nitro Component
Within your Nitro Component, add the following lines to the `application_controller.rb`

These lines give your component access to use Playbook Helpers such as `pb_rails()` which renders the Playbook kit, as well as the ability to find kit partials within the Playbook gem.

```ruby
# components/YOUR_COMPONENT_NAME/app/controllers/application_controller.rb

helper Playbook::PbKitHelper
```


## Add a test Playbook Kit
In your nitro component, in a view add a test kit to make sure Playbook is integrated correctly.

```erb
# components/YOUR_COMPONENT_NAME/app/views/.../index.html

<%= pb_rails("title", props: { text: "HELLO!!!!" }) %>
```