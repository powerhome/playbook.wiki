## Section 1
* New form methods defined in form_builder folder
* file naming convention `user_defined_field.rb`, module name `UserDefinedField`, method `user_defined(name, **options, props: {})`
* `**options` collects all other key value pairs passed to method and collects them in an `options: {}` hash
* new methods accept several arguments, including a name symbol, options hash, and props hash which can be passed onto playbook input kit
* Inheritance structure can be found in existing examples

### disclaim
* -> can't inherit without conventional naming: form methods inherit a super method which returns an html input tag with attributes parsed from the options hash

## Section 2
* must prepend your new field in `form_builder.rb`
* prepend(`UserDefinedField`) where UserDefinedField is the module you defined you method inside of... <- reword that

## Section 3
* test your newly defined method in doc examples
* add `<%= form.user_defined :name_argument, key1: "opt_value1", key2: "opt_value2", props: { prop_key: "prop_value" } %>` to bottom of form kit
* the arguments will be parsed like so `name: name_argument, options: { key1: "opt_value1", key2: "opt_value2",}, props: { prop_key: "prop_value" }