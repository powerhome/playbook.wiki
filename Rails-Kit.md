# Default Props
For a rails kit, the wrapping element of the kit should look like the following:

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

This is generate in the browser:
```html
<div class="pb_my_kit" id="awesome_id"></div>
```

## Default prop: classname
The user should be able to add their own classes to the kit, but not override the classes required by the kit.

```erb
<%= pb_rails("my_kit", props: { classname: "new_class" }) %>
```

This is generate in the browser:
```html
<div class="pb_my_kit new_class"></div>
```

## Default prop: data
The user should be able to pass in their own custom data attributes to the kit, but not override any that are required by the kit.

```erb
<%= pb_rails("my_kit", props: { data: {foo: "bar"} }) %>
```

This is generate in the browser:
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
