# Kit as a prop

## Example
You can setup your kit to accept other kits through a prop.

An example of this would be to extend `PBImage` with `PBAvatar`.  We want our avatar kit to use the image kit, but apply our own styling to the avatar kit.

#### Example Usage of PBAvatar
```erb
<%= pb_rails("avatar", props: {
    name: "Terry Johnson",
    size: "xs",
    image: {url: "https://randomuser.me/api/portraits/men/44.jpg"}
  }) %>
```

#### Setting up our PBAvatar Class to handle `image` prop to take in PBImage props

```rb
# Define view method for object.image
def image
    if is_set? configured_image
        pb_image = Playbook::PbImage::Image.new(configured_image)
        ApplicationController.renderer.render(partial: pb_image, as: :object)
    end
end
```

# Kit through block syntax