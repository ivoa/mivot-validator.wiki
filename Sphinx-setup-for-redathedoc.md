```shell
mkdir docs
cd docs
sphinx-quickstart
```

edit docs/source/conf.py

```shell
sphinx-build -b html source build
sphinx-apidoc --ext-autodoc ../mivot_validator -o source -f
```