# Type Checking
For all kits, the following helpers are available for type checking of a given prop.

```rb
def is_string?(value)
  value.is_a? String
end

def is_integer?(value)
  value.is_a? Integer
end

def is_boolean?(value)
  [true, false].include? value
end

def one_of?(value, options = [])
  options.include? value
end
```

#### Example usage
```rb
# my_kit.rb
def title 
    if is_string? configured_title
        # your code
    end
end
```

# Validation
There are also additional validation helpers:

```rb
## If the prop value is a valid boolean and is true
def is_true?(value)
  self.is_boolean?(value) && value == true
end

## If the prop value has been set
def is_set?(value)
  value != default_configuration
end
```

#### Example usage
```rb
# my_kit.rb
def title 
    if is_set? configured_title
        # your code
    end
end
```

# Setting Default Values
There are many cases where we will want to set a default value if a prop value has not been set. 
* [Default value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#default-value)
* [Adjusted value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#adjusted-value)
* [Concat value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#concat-value)
* [Merge value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#merge-value)
* [One of value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#one-of-value)
* [True value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#true-value)
* [False value](https://github.com/powerhome/playbook/wiki/Rails-Kit-Helpers#false-value)


## Default value
If a prop value has not been set, provide a default value

```rb
def default_value(value, default_value)
  self.is_set?(value) ? value : default_value
end
```

#### Example Usage
```rb
def title
  default_value(configured_title, "Enter title")
end
```

## Adjusted Value
If a prop value been set, adjust value - or show default value

```rb
def adjusted_value(value, adjusted_value, default_value)
  self.is_set?(value) ? adjusted_value : default_value
end
```

#### Example Usage
```rb
def variant_class
  adjusted_value(configured_variant, "#{configured_variant}_class", "default_class")
end
```

## Concat Value
Concat two values together. 
An example usage of this would be for classname. A user can pass in additional classes that will concat with classes defined within kit html partial.

```rb
def concat_value(value, value_2)
  self.is_set?(value) ? value_2+" "+value : value_2
end
```

#### Example Usage
```erb
# my_kit.html.erb
<%= content_tag(:"#{object.tag}", object.text, 
    class: object.classname("pb_my_kit")) %>
```

```rb
# my_kit.rb
def classname(ui_classes="")
  self.concat_value(configured_classname, ui_classes)
end
```

## Merge Value
Merge two objects. An example usage of this would be for data. A user can pass in additional html data attributes `<div data-foo="bar"></div>`, and it will merge with any data-attributes defined within the kit html partial.

```rb
def merge_value(value, value_2)
  value_2 ||= {}
  self.is_set?(value) ? value.merge(value_2) : value_2
end
```

#### Example Usage
```erb
# my_kit.html.erb
<%= content_tag(:"#{object.tag}", object.text, 
    class: object.data({foo: "bar"})) %>
```

```rb
# my_kit.rb
def data(ui_data={})
  self.merge_value(configured_data, ui_data)
end
```

## One of Value
Validate that the user has passed in a valid value, based on an array of options. If the value does not match available options, default to the default value passed.

```rb
def one_of_value(value, options = [], default = "")
  if self.is_set?(value)
    options.include?(value) ? value : default
  else
    default
  end
end
```

#### Example usage
```rb
def variant
  variant_options = %w(option1 option2)
  one_of_value(configured_variant, variant_options, "default value")
end
```


## True Value
If value passed by user is true, show true value, else show false.

```rb
def true_value(value, true_value = "", false_value = "")
  if self.is_set?(value)
    is_true?(value) ? true_value : false_value
  else
    false_value
  end
end
```

#### Example usage
```rb
def active
  true_value(configured_active, "is_active", "is_inactive")
end
```

## False Value
If value passed by user is false, show false value, else show true.

```rb
def false_value(value, false_value = "", true_value = "")
  if self.is_set?(value)
    is_true?(value) ? true_value : false_value
  else
    false_value
  end
end
```

#### Example usage
```rb
def active
  false_value(configured_active, "is_inactive", "is_active")
end
```