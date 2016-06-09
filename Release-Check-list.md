# Check-list for a Konstructs Release

## The server
* Make a new milestone release
* Make sure all relevant PR's and Issues are resolved.
* Move the remaining to the new milestone.
* The current milestone is now 100% completed.
* Tag a new release with `sbt release`.
* Update the release on the github releases page and point to the milestone and upload the JAR
* Close the milestone

## The client
* Make a new milestone release
* Make sure all relevant PR's and Issues are resolved.
* Move the remaining to the new milestone.
* The current milestone is now 100% completed.
* Tag the new release with `git tag 5 && git push --tags`.
* Close the milestone

## The webpage
* Write a blog post with release notes, possible videos, images and thank you notes to contributors.
* Update download links on the front page.
* Update download links on the download page (do not forgot to link to a matching server version).
* Update links on the roadmap to point to the current milestones.
* Read the roadmap and see if everything is up-to-date.

## Plugins
* Make a release of the official plugins that target the new server API:s
* Make sure that the packaged jar is built with Java 7.
* Upload the builds to GitHub
* Update the plugin list/download page.

## Ansible
* Update `group_vars/prod.yml` to point to the new server build.
* Possible update plugins manually on the server.
* Run Ansible `ansible-playbook -i inventory.ini -u root site.yml`
* Inspect the server logs and make sure everything works with `journalctl -u konstructs`

## Misc
* Edit the release tab on GitHub with the relevant release notes for client and server.
* Post a link in the relevant chat rooms in Gitter.