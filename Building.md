# Building distributions

`setup.py` is compatible with cx_Freeze. The release builds are built as follows.

Windows:

```
python3 setup.py bdist_msi
````

MacOS:
```
python3 setup.py bdist_dmg
```

## Future
[pyOxidizer](https://pyoxidizer.readthedocs.io/en/v0.8.0/packaging_binary_compatibility.html?highlight=windows#windows) seems a promising alternative to building redistributable binaries.