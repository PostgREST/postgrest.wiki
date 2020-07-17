If other people want to begin helping me with some of these items, here is what I do each time I make a release.

* Look through CHANGELOG to double-check how big of a jump the version increment should be. Bug fixes = patch, new features = minor, breaking changes = major.

> Don't be afraid to bump the major version for breaking changes, that is the correct thing to do. I sometimes like to wait and bundle a lot of breaking changes together over time so that there will be fewer major versions, but just remember that Google Chrome is at version 59 at the time of this writing, and Google is doing semantic versioning right.

* Create branch build-x.y.z from the top of master. This branch will allow us to bump versions and test that the code builds on all platforms. When We've finished our work this branch will be squashed, merged, and tagged. Bump the version in these files:
  * postgrest.cabal
  * app.json
  * docker/Dockerfile
* Update the "Unreleased" changelog entries to the new version
  * Add new empty "Unreleased" section for future work
* Build binaries on each platform (`stack install --local-bin-path /tmp`). I have Digital Ocean droplets whose images I save for repeated installs so that I don't have to re-install the Haskell environment.
  * Windows 10 x64 (I use Microsoft's free VirtualBox [image](https://developer.microsoft.com/en-us/microsoft-edge/tools/vms/))
  * CentOS 6 and 7
  * Ubuntu 16 x64 and x32
  * OS X (remember to run `strip` on the binary)
  * FreeBSD
* Upload the Ubuntu x64 binary to S3 for the Heroku buildpack to use
  * The binary should be named postgrest-x.y.z.w.tar.xz
  * This will require giving you permission to my S3 bucket, or we could find another place to host the binaries and update the buildpack accordingly
* Merge build branch, and tag master with vx.y.z.w
* `git push origin vx.y.z.w`
* Create new release https://github.com/begriffs/postgrest/releases/new
  * Name it vx.y.z.w from tag
  * Copy in changelog markdown entry to new release text
  * Compute hash of each binary and include SHAs in release text (I haven't been doing this but it would be nice)
  * Attach the binaries in Github form and upload them
* Tag a dockerhub release
  * Add new tag to https://hub.docker.com/r/begriffs/postgrest/~/settings/automated-builds/
  * Save it and click "Trigger"
  * Also trigger the nightly build from master
* Push to hackage
  * `stack sdist && stack upload`
* Spin down build servers
* Build, review, and push updated docs. I release a new docs version for each minor or major version, but continue editing in place for patch releases
  * (Some of this git workflow depends on the branching model we continue to use in the future)
  * check that docs master branch is ahead of previous version
  * create new vx.y branch on docs off master. Don't include the minor version here. Create vx.y and not vx.y.z.
  * In `conf.py`, change the `version` and `release`.
  * Enable the build for this branch on Read The Docs(you might have to build another branch such as "latest" to refresh available branchs on rtd)
  * Change docs root redirect to point at new version on Read The Docs

___

I used to update the homebrew formula for mac as well, but I no longer do that. However if someone wants to do that, here are my notes:

```bash
brew update
cd `brew --cellar`
git remote add begriffs https://github.com/begriffs/homebrew.git
brew edit postgrest
Change the url and sha256 fields
curl -L https://github.com/begriffs/postgrest/archive/vx.y.z.tar.gz | shasum -a 256
brew unlink postgrest
brew install postgrest
git checkout -b postgrest-x.y.z
git cm ‘PostgREST x.y.z’
push, send pr
```
