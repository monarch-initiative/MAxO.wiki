### RELEASE
---------------
Release Pipeline:
1. Merge all open pull requests
1. Pull changes from master to local repo
1. Open cmd
1. Cd MAxO/src/ontology
1. Create new branch (git checkout -B newbranch)
1. Just in case, update docker:
* docker pull obolibrary/odkfull
1. Sh run.sh make templates
1. Sh run.sh make prepare_release -B (or for testing sh run.sh make IMP=false prepare_release -B )
1. Commit all changed files to Github branch (nico will review pull request)
1. Request a curator to review, then merge to master
1. Click on code -> releases
1. Make new release, https://github.com/monarch-initiative/MAxO/releases/new
1. In Tag version: write v2019-10-13, everything else, write as you see fit. Hit: “Save”