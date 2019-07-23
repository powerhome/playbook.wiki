For all kits, we want the user to be able to add their own **id**, **data-attributes** and **classes**.

To do this, we have to write our kit html element in a specific way.  
The below examples are for a div.

### Simple kit
```
<%= content_tag(:div, "",
    id: object.id,
    data: object.data,
    class: object.classname) %>
```

### Kit with content
```
<%= content_tag(:div,
    id: object.id,
    data: object.data,
    class: object.classname) do %>
  <!-- content here -->
<% end %>
```

---

## Kit: id

#### Setting default id
```
# Adds id="my_chart" to kit by default
# User can override kit class
<%= content_tag(:div, "",
    id: object.id("my_chart"),
    data: object.data,
    class: object.classname) %>
```

#### User overriding id 
```
# User changing id to "custom-id"
<%= pb_rails("my_kit", props: { id: "custom-id" }) %>
```


## Kit: data attribues

#### Setting default data-attributes
```
# Adds data-foo="bar" to kit by default
# user can add additional data attributes
<%= content_tag(:div, "",
    id: object.id,
    data: object.data({foo: "bar"}),
    class: object.classname) %>
```

#### User adding additional custom data attributes
```
# User added data-toggle="#hello" to the kit
<%= pb_rails("my_kit", props: { data: { toggle:"#hello" } }) %>
```


## Kit: Set default kit classes

#### Setting default class
```
# Adds class="class-1 class-2" to kit by default
# User can add their own additional classes
<%= content_tag(:div, "",
    id: object.id,
    data: object.data,
    class: object.classname("class-1 class-2")) %>
```

#### User adding additional custom classes
```
# User added class="my-custom-class"
<%= pb_rails("my_kit", props: { classname: "my-custom-class" }) %>
```

---

The methods for these default props are defined in [PbKit::Base](https://github.com/powerhome/playbook/blob/master/app/pb_kits/playbook/pb_kit/base.rb).