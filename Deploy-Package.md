### Pre Steps:
1. python3 -m pip install --user --upgrade twine


### Steps to deploy `django_jalali` package:
1. Make sure the tests pass
2. Release updates:
  * Bump the version in `setup.py` following [Semantic Versioning](https://semver.org/)
  * Update `CHANGELOG.md` following [keep a changelog](https://keepachangelog.com/en/1.0.0/)
  * Commit the changes to master
  * Tag the master using `v<version>` format.
  * Push the master and new tag
3. python3 setup.py sdist bdist_wheel
3. python3 -m twine upload dist/*
