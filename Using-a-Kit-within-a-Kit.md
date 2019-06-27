# Kit as a prop

## Example
You can setup your kit to accept other kits through a prop.

An example of this would be to extend `PBImage` with `PBAvatar`.  We want our avatar kit to use the image kit, but apply our own styling to the avatar kit.

#### Example Usage of PBAvatar
The user can now pass in all PBImage props to image, like below:

```erb
<%= pb_rails("avatar", props: {
    name: "Terry Johnson",
    size: "xs",
    image: {url: "https://randomuser.me/api/portraits/men/44.jpg"}
  }) %>
```

## How to Guide

#### Setting up our PBAvatar Class to handle `image` prop to take in PBImage props

```rb
# Add image to PBAvatar PROPS
PROPS = [:configured_aria,
            :configured_classname,
            :configured_data,
            :configured_id,
            :configured_name,
            :configured_size,
            :configured_image].freeze
```

```rb
# Add image to PBAvatar Class initializer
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