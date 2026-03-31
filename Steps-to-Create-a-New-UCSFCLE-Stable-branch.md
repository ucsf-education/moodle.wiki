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
We do not want the + version (e.g v5.1.3+)
## Find out the latest 5.1 version
```
git tag 'v5.1.*'
```
## Create `UCSFCLE_501_STABLE` with the latest tag
```
git checkout v5.1.3
git checkout -b UCSFCLE_501_STABLE
git push --set-upstream origin UCSFCLE_501_STABLE
```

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

