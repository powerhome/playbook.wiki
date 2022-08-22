## Cadence: As Needed/ Once a week
Playbook releases happen on an as-needed basis but typically we are aiming for once a week around **Thursdays**. No deploys on Fridays!

## Rotation: **Haulted**
~Stephen Marshall~ Jasper Furniss (The Gatekeeper "GK") is the only one performing releases at the moment. The release team (Jason, Jon Jasper, and Stephen) would rotate on who would release every week before the rotation haulted.

## PR Limit for Releases: **~ 7 Approved PRs**
We aim to trigger a release when we have approximately 7 approved PRs. We chose this because after releasing Playbook with a large PR count a few times we have seen issues arise in Nitro when the PR count is much higher. This number is partially arbitrary and may be adjusted over time. 

## Release Process at a high level:
1. Alpha test your Playbook PR in Nitro with a Ninja
2. Once your alpha version has been approved by Ninjas, contact GK
3. GK will attach a "ready" label to your Playbook PR once they have reviewed your PR
4. GK will merge PR to Playbook `master`
5. A Playbook release is created.
5. (Optional) If the GK decides for any reason that the release needs smoke/regression testing, 
they may request additional Ninja testing. 
5. Once Ninja sealed, the version is merged to Nitro `master`.


