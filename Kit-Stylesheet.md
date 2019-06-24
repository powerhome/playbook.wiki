**Kit stylesheets are included globally.**

## Preventing style bleed
To prevent unintended style bleed, we should try to follow these guidelines:
* Keep out kit styles contained with an overall kit class.
* Make sure the kit class has a unique name

```scss
.pb_my_kit {
    /* My kit styles here */
}
```