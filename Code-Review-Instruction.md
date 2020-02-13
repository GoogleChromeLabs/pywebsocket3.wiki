# Create and send a pull request #

pywebsocket3 uses pull requests for reviewing.

1. Fork pywebsocket3, create a branch, commit modifications, and create/send a pull request. For how to create and send pull requests, see for example [Using pull requests](https://help.github.com/articles/using-pull-requests/).
2. Check if travis-ci is correctly passing.
3. Get an LGTM from the collaborators of pywebsocket3.
4. The collaborators of pywebsocket3 merge the pull request.

# Run all unit tests #

cd to the root directory of the repository, and run
```
$ python test/run_all.py --log_level debug -- -v
```

# Check coding style #

Run [yapf](https://github.com/google/yapf)
```
$ yapf --diff --recursive .
```

# Release #

Update version in setup.py, and commit.

[Create a release](https://help.github.com/articles/creating-releases/).

# Update DEPS in Chromium #

Update the revision number part in the rule for pywebsocket3