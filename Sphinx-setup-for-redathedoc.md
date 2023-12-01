```shell
mkdir docs
cd docs
sphinx-quickstart #answer no for for separate folders
```

edit docs/source/conf.py

```shell
sphinx-apidoc --ext-autodoc ../mivot_validator -o source -f
```