```shell
mkdir docs
cd docs
sphinx-quickstart #answer no for separate folders
```

edit docs/source/conf.py
edit docs/source/.readthedoc.yaml
https://blog.readthedocs.com/migrate-configuration-v2/

```shell
sphinx-apidoc --ext-autodoc ../mivot_validator -o source -f
```