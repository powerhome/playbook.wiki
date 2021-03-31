# Use this guide to create, test and release asynchronously.

#### When ready to test in Nitro
1. [Create an alpha release](https://github.com/powerhome/playbook/wiki/Cutting-an-Alpha)
2. Update Nitro to point to the alpha or if [rails only](https://gist.github.com/jasoncypret/ae382dd2ec99560d3ff255bd9dc369ce)
3. Run cobra scripts
4. Push updates & make a Nitro PR
5. Open a runway ticket, add testing details, assign Bryan as a tester, and PR owner as assignee. Use existing runway story if avaliable.
6. Inform Bryan in the Testing room and provide a runway ticket

#### After ninja seal
1. Confirm your branch has the latest from master
2. Announce in Engineering you are releasing and your number so there is no duplication
3. [Perform a standard release](https://github.com/powerhome/playbook/wiki/Release-Team-Guide#playbook-release-process-step-by-step) but this will only include your changes
4. Update Nitro with the release number
5. Once it's green, squash and merge (no need to re-test)