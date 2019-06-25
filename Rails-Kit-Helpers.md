# Kit Class Helpers
These are the available helpers for Kit Class.

## Type Checking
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

## Validation
There are also additional validation helpers:

```rb
def is_true?(value)
  self.is_boolean?(value) && value == true
end

def is_set?(value)
  value != default_configuration
end
```

## Setting Default Values

```rb
def default_value(value, default_value)
  self.is_set?(value) ? value : default_value
end

def adjusted_value(value, adjusted_value, default_value)
  self.is_set?(value) ? adjusted_value : default_value
end

def concat_value(value, value_2)
  self.is_set?(value) ? value_2+" "+value : value_2
end

def merge_value(value, value_2)
  value_2 ||= {}
  self.is_set?(value) ? value.merge(value_2) : value_2
end

def one_of_value(value, options = [], default = "")
  if self.is_set?(value)
    options.include?(value) ? value : default
  else
    default
  end
end

def true_value(value, true_value = "", false_value = "")
  if self.is_set?(value)
    is_true?(value) ? true_value : false_value
  else
    false_value
  end
end

def false_value(value, false_value = "", true_value = "")
  if self.is_set?(value)
    is_true?(value) ? true_value : false_value
  else
    false_value
  end
end
```