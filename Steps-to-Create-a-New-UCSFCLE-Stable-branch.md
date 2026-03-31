In this example, we are going to create a new stable branch called `UCSFCLE_501_STABLE`, which shares the same base as Moodle 5.1, `MOODLE_501_STABLE`.

# Environment Setup
## Clone from this [repo](https://github.com/ucsf-education/moodle)
```
git clone https://github.com/ucsf-education/moodle.git
cd moodle
```

## Set up these remotes and upstreams
```
git remote add upstream https://github.com/moodle/moodle.git
git remote add kaltura https://github.com/kaltura/moodle_plugin.git

git fetch --all
```
After that you environment should look like this: (run `git remote -vv`)
```
kaltura	https://github.com/kaltura/moodle_plugin.git (fetch)
kaltura	https://github.com/kaltura/moodle_plugin.git (push)
origin	https://github.com/ucsf-education/moodle.git (fetch)
origin	https://github.com/ucsf-education/moodle.git (push)
upstream	https://github.com/moodle/moodle.git (fetch)
upstream	https://github.com/moodle/moodle.git (push)
```

# Create `UCSFCLE_501_STABLE`
## Find out the latest tag on `MOODLE_501_STABLE`, e.g. v5.1.3
We do not want the + version (e.g v5.1.3+) because it appeared to be less stable from past experience.
## Find out the latest 5.1 version
```
git tag 'v5.1.*'
```
## Create `UCSFCLE_501_STABLE` with the latest tag (in this example, we find v5.1.3 is the latest release)
```
git checkout v5.1.3
git checkout -b UCSFCLE_501_STABLE
git push --set-upstream origin UCSFCLE_501_STABLE
```

## Update `.github/workflows/push.yml`
- Add `UCSFCLE_[0-9]+_STABLE` to `on:push:branches-ignore:` so that it won't trigger another run when we merge a pull request (because it has already run with the pull request before the merge).
- Configure it to run on pull request. Add `on:pull_request:`
- Enable submodule checkout in `name: Checking out code from ${{ env.GITHUB_REF_SLUG }}`
```diff
  PHPUnit:
    ... ...
    steps:
      - name: Checking out code from ${{ env.GITHUB_REF_SLUG }}
        uses: actions/checkout@v4
+       with:
+         submodules: true
```

The final should look like this:
```diff
on:
  push:
    branches-ignore:
      - main
      - MOODLE_[0-9]+_STABLE
+     - UCSFCLE_[0-9]+_STABLE
  workflow_dispatch:
  ... ...
+ pull_request:
... ...
  PHPUnit:
    ... ...
    steps:
      - name: Checking out code from ${{ env.GITHUB_REF_SLUG }}
        uses: actions/checkout@v4
+       with:
+         submodules: true
```
## Add `.github/dependbots`


## Add `.tugboat/config.yml`

## Add Kaltura's Plugins
### Find out the latest Kaltura tag for Moodle 5.1
Kaltura names its tags with kaltura's version number first, follows by a hyphen and then the Moodle version, e.g. 4.5.3-5.1
```
# Run this to find out the latest tag for Moodle 5.1
git tag --list '*-5.1'
```
We found `4.5.3-5.1` to be the latest tag. Merge this tag to `UCSFCLE_501_STABLE`.
```
git merge -X ours --allow-unrelated-histories 4.5.3-5.1
```

