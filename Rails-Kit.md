# Default Props
For a rails kit, the wrapping element of the kit should look like the following:

**For regular kits:**
```erb
<%= content_tag(:div, object.text
    id: object.id,
    data: object.data,
    class: object.classname("pb_my_kit")) %>
```

**For [block kits](https://github.com/powerhome/playbook/wiki/Rails-Kit#block-kits):**
```erb
<%= content_tag(:div,
    id: object.id,
    data: object.data,
    class: object.classname("pb_my_kit")) do %>
  CONTENT HERE
<% end %>
```

This allows for every kit to have the following props by default:
* id
* classname
* data

## Default prop: id
The user should be able to add their own unique id attribute to your kit.  

```erb
<%= pb_rails("my_kit", props: { id: "awesome_id" }) %>
```

This is generated in the browser:
```html
<div class="pb_my_kit" id="awesome_id"></div>
```

## Default prop: classname
The user should be able to add their own classes to the kit, but not override the classes required by the kit.

```erb
<%= pb_rails("my_kit", props: { classname: "new_class" }) %>
```

This is generated in the browser:
```html
<div class="pb_my_kit new_class"></div>
```

## Default prop: data
The user should be able to pass in their own custom data attributes to the kit, but not override any that are required by the kit.

```erb
<%= pb_rails("my_kit", props: { data: {foo: "bar"} }) %>
```

This is generated in the browser:
```html
<div class="pb_my_kit" data-foo="bar"></div>
```


# Adding a prop
To extend a kit to add another prop, view the following steps:

## Step 1:
Let's add the ability for the user to pass in the prop "title".

```rb
# my_kit.rb
PROPS = [:configured_classname,
          :configured_data,
          :configured_id,
          :configured_title, # Add configured_title to the PROPS
          :block].freeze
```

All of the props in the PROPS, should have `configured_` prepended.

## Step 2:
Now we need to add it to the class initializer
```rb
# my_kit.rb
def initialize(classname: default_configuration,
              data: default_configuration,
              id: default_configuration,
              title: default_configuration # <------ Add
              &block)
    self.configured_classname = classname
    self.configured_data = data
    self.configured_id = id
    self.configured_title = title # <------ Add
    self.block = block_given? ? block : nil
end
```

## Step 3:
Now we need to define the method for title

```rb
# my_kit.rb
def title
  if configured_title == default_configuration
    "If empty, show this string"
  else
    configured_title
  end
end
```

## Step 4:
Now use your new prop within your kit html

```erb
# my_kit.html.erb
<%= content_tag(:div, object.title
    id: object.id,
    data: object.data,
    class: object.classname("pb_my_kit")) %>
```

# Block Kits
A block kit can accept any html content, as well as regular props.

## Example Block Kit
A good example of a block kit, is the [Card](https://github.com/powerhome/playbook/tree/master/app/pb_kits/playbook/pb_card) kit. 

We want the user to be able to define any content they would like within the card, like so:

```erb
<%= pb_rails("card") do %>
    <div>
        User can pass any block of html here.
    </div>
<% end %>
```

And in the card kit html, we can call that content with `<%= object.yield(context: self) %>`
```erb
<%= content_tag(:div,
    id: object.id,
    data: object.data,
    class: object.classname("pb_card")) do %>
    <div><%= object.yield(context: self) %></div>
<% end %>
```

## Enabling kit to accept block content

### Step 1:
Enable the block content to be passed to your kit within the `my_kit.rb` file.

*Add `:block` to PROPS

```rb
# my_kit.rb
PROPS = [
          # ... other props ...
          :block].freeze
```

*Update the initializer*
```rb 
# my_kit.rb
def initialize(# ... other props ...
              &block)
    # ... other props ...
    self.block = block_given? ? block : nil
end
```

*Add the yield method*
```rb
# my_kit.rb
def yield(context:)
    context.capture(&block)
end
```

### Step 2:
Display the block content within your kit, with `<%= object.yield(context: self) %>`.

```erb
# my_kit.html.erb
<%= content_tag(:div,
    id: object.id,
    data: object.data,
    class: object.classname("pb_my_kit")) do %>
    <div><%= object.yield(context: self) %></div>
<% end %>
```