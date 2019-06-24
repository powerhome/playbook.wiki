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
PROPS = [
          # ... other props ...
          :block].freeze
```

*Update the initializer*
```rb 
      def initialize(
                   # ... other props ...
                   &block)
        # ... other props ...
        self.block = block_given? ? block : nil
      end
```

*Add the yield method*
```rb
def yield(context:)
    context.capture(&block)
end
```

### Step 2:
Display the block content within your kit, with `<%= object.yield(context: self) %>`.

```erb
<%= content_tag(:div,
    id: object.id,
    data: object.data,
    class: object.classname("pb_card")) do %>
    <div><%= object.yield(context: self) %></div>
<% end %>
```