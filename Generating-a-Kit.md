In playbook, there is a kit generator.

## Usage
```bash
rails generate kit "Button"
```

##### Options
```bash
# Defining props
rails generate kit "Button" --props text variant disabled
```

##### Defining props with type
```bash
# Defining props with type
rails generate kit "Button" --props text:string variant:array disabled:boolean
```

When props with type is passed through the generator, it will kickstart your Kit Class in `my_kit.rb` by providing base validation.

```rb
def disabled
  true_value(configured_active, "true value", "false value")
end

def text
  default_value(configured_title, "")
end

def variant
  variant_options = %w(option1 option2)
  one_of_value(configured_variant, variant_options, "")
end
```


### Rails Kit
```bash
Create RAILS kit? (y/N)
# If your kit will need a rails version, type `y` and hit enter
```

### React Kit
```bash
Create REACT kit? (y/N)
# If your kit will need a react version, type `y` and hit enter
```