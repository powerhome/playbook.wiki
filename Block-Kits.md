# Block Kits
A block kit can wrap around any html content, and that content be displayed within the kit html.

## Example Block Kit
A good example of a block kit, is the "Card" kit. 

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