### For new release

* Look through CHANGELOG to double-check how big of a jump the version increment should be. Bug fixes = patch, new features = minor, breaking changes = major.

> Don't be afraid to bump the major version for breaking changes, that is the correct thing to do. I sometimes like to wait and bundle a lot of breaking changes together over time so that there will be fewer major versions, but just remember that Google Chrome is at version 59 at the time of this writing, and Google is doing semantic versioning right.

* Create branch build-x.y.z from the top of master. This branch will allow us to bump versions and test that the code builds on all platforms. When We've finished our work this branch will be squashed, merged, and tagged. Bump the version in these files:
  * postgrest.cabal
  * app.json
  * ~~docker/Dockerfile~~(automated now)
* Update the "Unreleased" changelog entries to the new version
  * Add new empty "Unreleased" section for future work
* ~~Build binaries on each platform~~(automated now)
* Merge build branch, and tag master with vx.y.z.w
* `git push origin vx.y.z.w`
* ~~Create new release~~(automated now)
  * ~~Name it vx.y.z.w from tag~~
  * ~~Copy in changelog markdown entry to new release text~~
  * Compute hash of each binary and include SHAs in release text (I haven't been doing this but it would be nice)
  * ~~Attach the binaries in Github form and upload them~~
* ~~Tag a dockerhub release~~(automated now)
* Push to hackage
* Build, review, and push updated docs. I release a new docs version for each minor or major version, but continue editing in place for patch releases
  * (Some of this git workflow depends on the branching model we continue to use in the future)
  * check that docs master branch is ahead of previous version
  * create new vx.y branch on docs off master. Don't include the minor version here. Create vx.y and not vx.y.z.
  * In `conf.py`, change the `version` and `release`.
  * Enable the build for this branch on Read The Docs(you might have to build another branch such as "latest" to refresh available branchs on rtd)
  * Change docs root redirect to point at new version on Read The Docs

### For new nightly 

```
git tag -f nightly
git push -f upstream nightly
```