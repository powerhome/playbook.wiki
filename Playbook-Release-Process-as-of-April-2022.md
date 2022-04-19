## Cadence: As Needed/ Once a week
Playbook releases happen on an as-needed basis but typically we are aiming for once a week around **Thursdays**

## Rotation: **Haulted**
Stephen Marshall (The Gatekeeper) is the only one performing releases at the moment. The release team (Jason, Jon Jasper, and Stephen) would rotate on who would release every week before the rotation haulted.

## PR Limit for Releases: **5-7 Approved PRs**
We aim to trigger a release when we have 5-7 approved PRs but no more than 10. We chose this because after releasing Playbook with a large PR count a few times we have seen issues arise in Nitro.

## Release Process at a high level:
1. Alpha test your Playbook PR in Nitro with a Ninja
2. Once your Alpha version has been approved by ninjas attach a "ready" label to your Playbook PR
3. Merge PR to Playbook Master 
4. Update Ruby Gem and NPM Package
5. Update Playbook Version in Nitro


