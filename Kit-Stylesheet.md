Kit stylesheets are included globally. We have to be careful not to introduce unintended style bleed on pages where the kit is included. To prevent this, we should always keep our kit styles contained within an overall kit class.

```scss
.pb_my_kit {
    /* My kit styles here */
}
```