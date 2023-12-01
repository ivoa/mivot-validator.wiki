```shell
mkdir docs
cd docs
sphinx-quickstart #answer no for separate folders
```

- edit docs/source/conf.py
- edit docs/source/.readthedocs.yaml
https://blog.readthedocs.com/migrate-configuration-v2/
- set the path of the file in the advanced settings

```shell
sphinx-apidoc --ext-autodoc ../mivot_validator -o source -f
```

- https://realpython.com/pypi-publish-python-package/