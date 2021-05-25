In most cases, you can follow these instructions to generate a Runway ticket when upgrading Nitro to a new version of Playbook:

1. Create a new Runway ticket with a description and title e.g. "Playbook 9.16.0".
2. Create a Nitro PR and be sure to prefix the PR title with [RUNWAY_TICKET_ID] e.g. "[NUXE-123]" (brackets included!)
3. Make sure the PR also has the "milano" label to ensure Flight Control properly picks up the review environment and also reports that info within the Runway ticket you just created.
4. Add a reviewer to the Runway Ticket e.g. Bryan Reed (or other Nitro devs from PRs/Issues)
    - Note: adding associated devs will provide them with valuable insight
5. Add the [GITHUB_PR_NUMBER] to the end of the Runway ticket title.
6. Notify the reviewer in the Nitro UX Testing Connect room and provide the Runway ticket link with any extra information you may need to give to provide expectations or context. (hint: adding this to the ticket doesn't hurt either)