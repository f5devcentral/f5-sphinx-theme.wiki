# How to cut releases

1. Update [Development Status](https://github.com/f5devcentral/f5-sphinx-theme/blob/master/setup.py#L53) in setup.py.
2. Bump version in [__init__.py](./f5-sphinx-theme/__init__.py).
3. [Draft a new Release](https://github.com/f5devcentral/f5-sphinx-theme/releases/new)
4. Mark the release as pre-release for all alpha and beta releases.

When you create a new release tag that doesn't contain an alpha or beta designation, the deploy job will kick off in Travis-CI. This builds the package and deploys it to Pypi.