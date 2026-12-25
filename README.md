# afmip

`afmip` is the MicroPython package manager for AiFlow. This repository
hosts a shared package index and compiled `.mpy` files for AiFlow devices.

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

The DLight Unit library (`unit.dlight`) is distributed under the MIT License.

> Copyright (c) 2024 M5Stack Technology CO LTD
>
> Permission is hereby granted, free of charge, to any person obtaining a copy
> of this software and associated documentation files (the "Software"), to deal
> in the Software without restriction, including without limitation the rights
> to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
> copies of the Software, and to permit persons to whom the Software is
> furnished to do so, subject to the following conditions:
>
> The above copyright notice and this permission notice shall be included in all
> copies or substantial portions of the Software.
>
> THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
> IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
> FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
> AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
> LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
> OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
> SOFTWARE.
