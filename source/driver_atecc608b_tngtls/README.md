# ATECC608B TNGTLS driver

These four Python files correspond to the compiled driver_atecc608b_tngtls 0.1.0-dev package. The AiFlow adaptation includes the module version update of 2026-12-18. Each file retains its original notices. See [package notices](../../NOTICES.md) and [LGPL 2.1](../../LICENSES/LGPL-2.1.txt).

## Rebuild the bytecode

Use mpy-cross from [MicroPython v1.28.0](https://github.com/micropython/micropython/tree/e0e9fbb17ed6fd06bb76e266ae554784c9c80804/mpy-cross). Build it with make in its mpy-cross directory and put the resulting executable on PATH. Run the following commands from this directory in a POSIX shell.

```sh
mkdir -p build/driver/atecc608b_tngtls
for file in __init__ atecc atecc_asn1 atecc_cert_util
do
    mpy-cross -X emit=bytecode -s "driver/atecc608b_tngtls/$file.py" - < "$file.py" > "build/driver/atecc608b_tngtls/$file.mpy"
done
sha256sum build/driver/atecc608b_tngtls/*.mpy
```

Read the artifact hash from the [package index](../../packages/driver_atecc608b_tngtls.json). The file with that name in the [blob directory](../../blobs/) is the JSON manifest. Compare the output hashes with the corresponding entries in its files object.
