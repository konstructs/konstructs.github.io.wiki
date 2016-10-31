# Check-list for a Konstructs Release

## The server
* Make a new milestone release
* Make sure all relevant PR's and Issues are resolved.
* Move the remaining to the new milestone.
* The current milestone is now 100% completed.
* Tag a new release with `sbt release`.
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
* Update variables in `Makefile` and do a `make version`
* Read the roadmap and see if everything is up-to-date.

## Plugins
* Update the plugin list/download page.

## Ansible
* Update `group_vars/prod.yml` to point to the new server build.
* Possible update plugins manually on the server.
* Run Ansible `ansible-playbook -i inventory.ini -u root site.yml`
* Inspect the server logs and make sure everything works with `journalctl -u konstructs`

## Misc
* Edit the release tab on GitHub with the relevant release notes for client and server.
* Post a link in the relevant chat rooms in Gitter.