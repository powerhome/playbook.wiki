# Kit as a prop

## Example
You can setup your kit to accept other kits through a prop.

An example of this would be to extend `PBImage` with `PBAvatar`.  We want our avatar kit to use the image kit, but apply our own styling to the avatar kit.

### Example Usage of PBAvatar
```erb
<%= pb_rails("avatar", props: {
    name: "Terry Johnson",
    size: "xs",
    image: {url: "https://randomuser.me/api/portraits/men/44.jpg"}
  }) %>
```

# Kit through block syntax