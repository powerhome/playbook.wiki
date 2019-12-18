# My Work
##### GOAL: Focus around getting our form kits built and used in Huddle

[BT Leadership](https://powerhrg.zoom.us/j/511613693)

10th - 13th
---

## Done

- [x] Ping Vince about Job Postings
- [x] Runway Stories
- [x] UX Planning
- [x] Re-Write Job Descriptions
- [x] Visual Plan for Group Structure

---

## Working

- [ ] Huddle Project Design
- [ ] Spacing variables export



---


## This week
- [ ] Call 4WheelParts
- [ ] Meet with Carlos & Diego
- [ ] Updated table stuff for dashboard
- [ ] User kits territory revert
- [ ] Global navigation
- [ ] Playbook 3.2.0 Release
- [ ] Expenses
- [ ] Jon’s Review Doc
- [ ] Loop through and add all doc examples to Nitro

---



The kits for playbook at used to build prototypes, and the UI for huddle. The new tech at power uses kits as well as there are plans to update work at power UI to use kits. 

The process now follows very closely to the product > delivery process. The kit is not created unless it has business value and has been through many rounds of design feedback and revisions (much of this is with stakeholders across the business). This is usually done through clickable prototypes, and a great deal of design changes happen at this stage. After it’s decided to do it, a process to scrutinize the naming, and and make sure the design tokens align with the design system as a whole. The design system is orchestrated carefully and represents the future look of Nitro. Every kit that gets added is met with a great deal of questioning, and we look at how it fits into the system. At this time the kits are created in Playbook, and the same version of the kit is created to match 100% in sketch our design software. The


Developing on playbook:
Testing on playbook, developing on playbook. A long flow. 

On change event - Better syncing with 

Battle tested - 



How many playbook kits have you built? How many have to built from scratch?

How many of the react components are being used by other teams on Nitro?


## FUTURE
- [ ]  🛤   Visualize usability lab
- [ ] Partial for filters in playgrounds
- [ ] Updated Nav Playgrounds
- [ ] Power stack overflow for playbook - Ben L. Tag for Playbook
- [ ] Mock for future of Nitro
- [ ] LMS - Looking into maybe after PB & Sisense settles down -After VP
- [ ] Body kits - reading mode (line height, max-width)
- [ ] Rebuild track page using kits and timeline kit
- [ ] Get screenshots of prezo from Tim. Sale to install
- [ ] Dropdown on PO is wrong style
- [ ] Build timeline for sales process from customer, and internal views
- [ ] 3D product demo
- [ ] Multiple photo capture for home tour. Stacked visual on home tour
- [ ] Congratulate team next week over call outs
- [ ] Catch me up on navigation structure and fixes
- [ ] How do we get the nitro nav in our prototypes
- [ ] Blog and build more public content
- [ ] Take in new info - podcasts, books, documentaries 
- [ ] Tech at power examples for the BT team
- [ ] Sketch Data [Using the new Data feature in Sketch 52 - Design + Sketch - Medium](https://medium.com/sketch-app-sources/using-the-new-data-feature-in-sketch-52-daee8403cabb)
- [ ] Labels in kits [Labels on Kits - Google Docs](https://docs.google.com/document/d/1VppIWunyKK8vXyCqHlVCEHDEiTqsj93GSaJ1KoD-24E/edit)
- [ ] Padding & Spacing for Kits [Margin and spacing - Google Docs](https://docs.google.com/document/d/1lR1zEe6or-0UqIrRoMIMlPTSLZAxVxv6OivNIdhXdlE/edit)
- [ ] Pagination Kit
- [ ] Input Kits to take blocks
- [ ] Come up with a list of topics for learning session
- [ ] Download Netflix Movies to workday server
- [ ] Retro link early
- [ ] Start a Team support document
- [ ] Look at building kits and what phase they being to
- [ ] Explore animations for home tour (Stephen, Jon, Jason)
- [ ] Write remote work expectations
- [ ] New Hire Strategy (NEW HIRES SHOULD START TO DO THE WORK, BUT UX LEAD SHOULD PRESENT FOR TIME BEING)
- [ ] [A successful Git branching model » nvie.com](https://nvie.com/posts/a-successful-git-branching-model/)
[GitHub - nvie/gitflow: Git extensions to provide high-level repository operations for Vincent Driessen’s branching model.](https://github.com/nvie/gitflow)


---

##### BOXBOARD


- [ ] map out BoxBoard next steps
- [ ] Spend time on BoxBoard





Playbook has a rake task to make releasing easier.

If you are not an owner of the [`playbook_ui` gem](https://rubygems.org/gems/playbook_ui) and [`playbook-ui` package](https://www.npmjs.com/package/playbook-ui), then first ask a member of the UX to add you. You must have/create a free rubygems.org and npmjs.com account first.

### Cadence
Playbook releases operate on a weekly release schedule. We will cut a new release every Thursday. If we do not have enough to make an impactful release, we may defer until we have a more substantial version. We may also skip a release during a holiday week. We will cut any critical patches as needed.

### Release Team
The releases are handled by these people: @jasoncypret @thestephenmarshall @jasperfurniss @kre8sions. The responsibility will rotate each week.

---

## Update Playbook's Version

```rb
make shell
rake app:pb_release:version
```

![](https://d2y84jyh761mlc.cloudfront.net/items/233u2D23220W2W0W0k2s/Screen%20Shot%202019-12-11%20at%202.28.13%20PM.png)

### Determining the version

Playbook will adhere as closely as possible to the [Semantic Versioning Guidlines](https://semver.org/#semantic-versioning-specification-semver) when creating new release versions. 

**It is important that the contributor responsible for creating the release gathers information from `CHANGELOG.md` in order to determine the type of release to be made: `minor`, `major`, `patch`, `pre` or `rc`**

- [`major`](https://semver.org/#spec-item-8) **2**.0.0 - ***Non-backwards compatible** updates to kits, major architectural changes or redesigns
- [`minor`](https://semver.org/#spec-item-7) 1.**1**.0 - New kits, updates to kit props, display or logic that are ***backwards compatible**
- [`patch`](https://semver.org/#spec-item-6) 2.0.**1** - **backwards compatible** bug fixes
- [`pre` || `rc`](https://semver.org/#spec-item-9) - Pre-release versions not for production used for testing functionality

After you have made your selection, please commit your changes and create a PR to merge the release branch to `master`.

---

## Releasing New Version

### Pre-requisites

1. You must be a NPM contributor for [playbook-ui](https://rubygems.org/gems/playbook_ui)
2. You must be a Ruby Gems contributor for [playbook_ui](https://rubygems.org/gems/playbook_ui)

### Pushing the Release
The release team will be responsible for finalizing the changelog and determining if the release is major, minor, or a patch. Once the release branch has been merged to  `master` the release can be generated.

Before running this confirm you are on `master`, that you have increased the version, and your version PR has been merged to `master`. Once your PR is merged, checkout the `master` branch and pull in your changes. Next, run the following:

```rb
make shell
rake app:pb_release:push
```

After this is complete be sure and add a more detailed description of the release https://github.com/powerhome/playbook/releases as well as the changelog.

---

## Post-Release
Once the release is published the release team will setup the next milestone and point the base branch to the next release branch. This will insure all new PR’s are pointed to the correct release, and allow for easy tagging to the [release milestones]([Milestones - powerhome/playbook · GitHub](https://github.com/powerhome/playbook/milestones)).

