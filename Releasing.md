# Get latest sources:

    git pull

# Change version in decompyle3/version.py:

    $ emacs decompyle3/version.py
    $ source decompyle3/version.py
    $ echo $__version__
    $ git commit -m"Get ready for release $__version__" .

# Update ChangeLog:

    $ make ChangeLog

#  Update NEWS.md from ChangeLog:

    $ emacs NEWS.md
    $ make check
    $ git commit --amend .
    $ git push   # get CI testing going early

# Make sure pyenv is running and check newer versions

    $ admin-tools/check-versions.sh

# Make packages and check

    $ . ./admin-tools/make-dist.sh
	$ twine check dist/decompyle3-${__version__}*

# Release on Github

Goto https://github.com/rocky/python-decompyle3/releases/new

Now check the *tagged* release. (Checking the untagged release was previously done).

Todo: turn this into a script in `admin-tools`

    $ pushd /tmp/gittest
    $ pip install -e git://github.com/rocky/python-decompile3.git@$__version__#egg=decompyle3
    $ decompyle3 --version
    $ decompyle3 src/decompyle3/__pycache__/__pkginfo__.cpython-38.pyc
    $ pip uninstall decompyle3
    $ popd

Goto https://github.com/rocky/python-decompile3/releases/new

# Upload to PyPI

    $ twine upload dist/decompyle3-${__version__}*

Check on https://pypi.org/project/decompyle3/

# Pull tags:

    $ git pull --tags

# Move dist files to uploaded

    $ mv -v dist/decompyle3-${__version__}* dist/uploaded

# Bump version to dev

In `decompyle3/version.py` bump number and add `.dev0`.


