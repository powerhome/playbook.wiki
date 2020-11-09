As kits age and new enhancements are added, occasionally you might need to plan a deprecation for a prop within a kit. Prop deprecation provides a pathway for the eventual removal of a prop without introducing breaking changes. 

## Rails

To deprecate a prop for a Rails kit, simply add the `deprecated: true` prop attribute as seen in this hypothetical example:

**Deprecate the `required` prop. **

```
prop :required, type: Playbook::Props::Boolean,
                      deprecated: true,
                      default: false
```

By doing this, you are indicating to consumers of the kit that they should no longer rely on the prop named `required` and consider removing any instances of the prop use before moving to the next major version of Playbook. One additional thing to note here is that during development mode only, additional cli logging will be provided which indicates `[prop] is deprecated and will be removed a future release`. 

## React

Deprecating props within the React version of a kit is similar to the above with two major differences:

1. You must first `import { deprecatedProps }` from the same place that `globalProps` is imported from. 

`import { deprecatedProps } from '../utilities/globalProps.js'`

2. You have to call the function `deprecatedProps`, passing two arguments: `kit` which represents the name of the kit for display purposes and `props` which is an object containing the props you are deprecating. 

This will have the effect of not only documenting your intent, but will also produce a console warning in the browser during development when the kit prop(s) are used. The message will indicate `[prop] is deprecated and will be removed a future release`. 

## Enhancing your documentation

There is a time and place for code comments and no better time and place than during deprecation. It is very sensible to provide important notes when and where you can for the sake of increasing clarity amongst devs. Take the following example comment:

`name = '', //deprecated - please use title instead`

When we do this, it is very clear to devs who follow up later with changes to understand the intent. There is no hard and fast rule to adding code comments, but a commendable approach is to keep it simple and to the point.