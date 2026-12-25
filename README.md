# afmip

`afmip` is the MicroPython package manager for AiFlow. This repository
hosts a shared package index and compiled `.mpy` files for AiFlow devices.

The registry covers seven categories: Unit, Driver, Hat, Chain, Atom, Cap and Module. Search results depend on your device and firmware.

## Configure the registry

On a device that supports `afmip`, set the library index URL to the registry
root:

```text
https://hlym123.github.io/afmip/
```

The packages available to your device depend on its board, firmware version
and the dependencies required by each package.

## Find and install a package

Use the MicroPython REPL to search for the DLight Unit:

```python
import afmip

print(afmip.search("dlight"))
```

If the results include `unit_dlight`, install it by package ID. The package
manager resolves dependencies and installs the required driver.

```python
afmip.install("unit_dlight")
print(afmip.list())
print(afmip.show("unit_dlight"))
```

Restart the interpreter before importing the installed module:

```python
from unit.dlight import DLightUnit
```

## Package names and versions

Official package IDs follow the `<category>_<name>` convention. For example,
install `unit_dlight` and import `unit.dlight`.

By default, `afmip` prefers compatible stable releases. If only a development
version is compatible, it can install that version. Development versions
may not have been tested with the physical accessory.

To install a specific version, start a fresh interpreter session and run:

```python
import afmip

afmip.install("unit_dlight", version="0.1.0-dev")
```

## Uninstall a package

In a fresh session, remove the package before importing it:

```python
import afmip

afmip.uninstall("unit_dlight")
```

## License notices

See [License notices](NOTICES.md) for package attribution, license terms and links to corresponding source where required.
