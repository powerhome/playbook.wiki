## Kit: Set default kit id

```
# Adds id="my_chart" to kit by default
# User can override kit class
<%= content_tag(:div, "",
    id: object.id("my_chart"),
    data: object.data,
    class: object.classname) %>
```


## Kit: Set default kit data-attributes

```
# Adds data-foo="bar" to kit by default
# user can add additional data attributes
<%= content_tag(:div, "",
    id: object.id,
    data: object.data({foo: "bar"}),
    class: object.classname) %>
```


## Kit: Set default kit classes

```
# Adds class="class-1 class-2" to kit by default
# User can add their own additional classes
<%= content_tag(:div, "",
    id: object.id,
    data: object.data,
    class: object.classname("class-1 class-2")) %>
```