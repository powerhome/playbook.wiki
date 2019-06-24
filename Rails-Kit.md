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

```
<%= pb_rails("my_kit", props: { id: "awesome_id" }) %>
```

This is generate in the browser:
```html
<div class="pb_my_kit" id="awesome_id"></div>
```

## Defautl prop: classname