Check out the branch that you want the new plugin to be in, e.g. `ucsfcle_32_devel`
```
$ git checkout -b ucsfcle_32_devel -t UCSFCLE_32_STABLE
```

Add the new plugin as submodule, e.g. [OU Blog](https://github.com/moodleou/moodle-mod_oublog).  If you know there is a branch on the plugin that corresponds to your Moodle's version, please specify with `-b` option, e.g. `-b MOODLE_32_STABLE`. (In our branches, we prefer `git://` over `http://` or `https://`, for consistency.)
```
$ git submodule add -b MOODLE_32_STABLE git://github.com/moodleou/moodle-mod_oublog.git mod/oublog
```

At this point, a submodule is added to the bottom of your `.gitmodules` file.  Edit this file and organize submodules in  alphabetical order by submodule name (path name).

Commit it!
```
$ git commit -am"Added mod/oublog submodule."
```
After testing and when you are ready to merge to the STABLE branch, do this:
```
$ git pull
$ git push . HEAD:UCSFCLE_32_STABLE
```