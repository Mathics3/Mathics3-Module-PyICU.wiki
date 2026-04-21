<!-- markdown-toc start - Don't edit this section. Run M-x markdown-toc-refresh-toc -->
**Table of Contents**

- [Get latest sources:](#get-latest-sources)
- [Change version in Mathics3-Module-PyICU/version.py](#change-version-in-mathics3-module-pyicuversionpy)
- [Make release branch:](#make-release-branch)
- [Check that Mathics3 isn't broken with this code:](#check-that-mathics3-isnt-broken-with-this-code)
- [Update Changes](#update-changes)
- [Update `NEWS.md` from `ChangeLog`](#update-newsmd-from-changelog)
- [Check the package from GitHub and then .](#check-the-package-from-github-and-then-)
- [Make packages, check, and tag](#make-packages-check-and-tag)
- [Release on GitHub](#release-on-github)
- [Get on PyPI](#get-on-pypi)
- [Push and Pull tags:](#push-and-pull-tags)
- [Move dist files to uploaded](#move-dist-files-to-uploaded)
- [Bump version](#bump-version)

<!-- markdown-toc end -->

# Get latest sources:

    git pull

If we are tracking an API change, check `.github/workflows` to see if we can use PyPI packages instead of GitHub repositories.


# Change version in Mathics3-Module-PyICU/version.py

update `__version__` in `pymathics/icu/version.py`

```shell
$ source pymathics/icu/version.py # to set in POSIX shell
$ echo $__version__
```

# Make release branch:

```shell
$ git checkout -b release-$__version__
$ git commit -m"Get ready for release $__version__" .
```

# Check that Mathics3 isn't broken with this code:

```shell
$ make check
```

# Update Changes

```shell
$ make ChangeLog
$ codespell ChangeLog
```

If there are errors, fix the errors and:


    $ mv -v ChangeLog.spell-corrected
    $ mv -v ChangeLog.orig ChangeLog
    $ diff -u ChangeLog ChangeLog.spell-corrected > ChangeLog-spell-corrected.diff

# Update `NEWS.md` from `ChangeLog`

    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

# Check the package from GitHub and then .

Todo: turn this into a script in `admin-tools`

```
        $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest; pushd /tmp/gittest
        $ pyenv local 3.12.6  # or some other non-current version
        $ pip install -e git+https://github.com/Mathics3/Mathics3-Module-PyICU.git#egg=mathics3_module_pyicu
        $ pip show mathics3_module_pyicu
        $ mathics3
        In[1]:= $Language="German"
        Out[1]= "German"
        In[2]:= Alphabet[]
        Out[2]= {a, ä, b, c, d, e, f, g, h, i, j, k, l, m, n, o, ö, p, q, r, s, ß, t, u, ü, v, w, x, y, z}
        In[3]:= AlphabeticOrder["Papá", "Papagayo", "Spanish"]
        Out[3]= 1
		Exit[]
        $ pip uninstall mathics3_module_pyicu
        $ popd
```

# Make packages, check, and tag

```
        $ ./admin-tools/make-dist.sh
        $ twine check dist/mathics3_module_pyicu-$__version__*
        $ tar -tf dist/mathics3_module_pyicu-${__version__}.tar.gz

```

Try out the tar or the wheel in a separate Python version

    $ cd dist
    $ pyenv local *not_currenv_python*
	$ pip install mathics3_module_pyicu-${__version__}-py3-none-any.whl
	$ cd ..

# Release on GitHub

Goto https://github.com/Mathics3/Mathics3-Module-PyICU/releases/new

Set version, copy in `NEWS.md` item, upload binaries.

Now check the *tagged* release. (Checking the untagged release was previously done.)

Todo: turn this into a script in `admin-tools`

```
        $ [[ ! -d /tmp/gittest ]] && mkdir /tmp/gittest
        $ pushd /tmp/gittest
        $ pip install -e git+https://github.com/Mathics3/Mathics3-Module-PyICU.git@$__version__#egg=mathics3_module_pyicu
        $ pip uninstall mathics3_module_pyicu
        $ popd
```
# Get on PyPI

```
        $ twine upload --verbose dist/mathics3_module_pyicu-${__version__}*
```

Check on https://pypi.org/project/Mathics3-Module-PyICU/

# Push and Pull tags:

        $ git pull --tags

# Move dist files to uploaded

        $ mv -v dist/mathics3_module/pyicu-${__version__}* dist/uploaded

# Bump version

* Update `__version__` to `NEXT_VERSION.dev0`
