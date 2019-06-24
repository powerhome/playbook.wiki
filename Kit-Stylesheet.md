## Preventing style bleed
To prevent unintended style bleed, we should try to follow these guidelines:
* Keep kit styles contained with an overall kit class.
* Make sure the kit class has a unique name
* Do not target element tags at a global level

**DO**
```scss
.pb_my_kit {
    /* My kit styles here */

    .avatar {
        width: 100px;
    }

    p {
        color: red;
    }
}
```

**DON'T**
```scss
.pb_my_kit {
    /* My kit styles here */
}

.avatar {
    width: 100px;
}

p {
    color: red;
}
```