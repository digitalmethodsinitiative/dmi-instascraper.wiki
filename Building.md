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