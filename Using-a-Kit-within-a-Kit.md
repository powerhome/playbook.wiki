# Kit as a prop

## Example
You can setup your kit to accept other kits through a prop.

An example of this would be extending `PbImage` with `PbAvatar`.  

We want our PbAvatar kit to use the PbImage kit, and utilize all of it's props. 
* We don't want to re-construct an image with all of it's options
* We don't want to have to re-initialize all the props through PbAvatar


**Expected Result:**
```html
<div class="pb_avatar_xs" title="Terry Johnson">
    <img src="http://image-to-terry-avatar.jpg" />
</div>
```

#### Example Usage of PbAvatar
The user can now pass in all PbImage props to image, like below:

```erb
<%= pb_rails("avatar", props: {
    name: "Terry Johnson",
    size: "xs",
    image: {url: "http://image-to-terry-avatar.jpg"}
  }) %>
```

## How to Guide

#### Setting up our PbAvatar Class to handle `image` prop to take in PbImage props

```rb
# Add image to PbAvatar PROPS
PROPS = [# other props ...
            :configured_image].freeze
```

```rb
# Add image to PbAvatar Class initializer
def initialize( # other props ...
              image: default_configuration)
  # other props ...
  self.configured_image = image
end
```

```rb
# Define view method to display object.image
def image
    if is_set? configured_image
        pb_image = Playbook::PbImage::Image.new(configured_image)
        ApplicationController.renderer.render(partial: pb_image, as: :object)
    end
end
```

#### Displaying the image in avatar rails html partial

```erb
<%= content_tag(:div,
    id: object.id,
    data: object.data(initials: object.initials),
    class: object.classname(object.kit_class),
    aria: object.aria) do %>
  <%= object.image %> # <------ This tag displays the image
<% end %>
```

# Kit through block syntax
If you want your users to have the ability to pass in any kits or HTML as content, you would want to use the block syntax.

This requires less setup, as we don't need to specifically define kits to be passed. They can pass *anything*.

## Example
In this example, a user can pass in any kit or HTML within the block.
Here the user is passing in an PbIcon kit with text to a PbButton kit:

```erb
<%= pb_rails("button") do %>
  <%= pb_rails("icon", props: { icon: "users", fixed_width: true }) %>
  <span>Button with Block Content</span>
<% end %>
```

The difference between this option and the one above is that the user could pass in an image and text, or a heading. Anything that is passed into the block, will appear in where `<%= object.yield(context: self) %>` is defined in the kit rails html partial. But in the example above, we are stating an image is expected as an option, and have a specific way to use/place it within the kit.