# copy-fail

`copy-fail` is a small compatibility script for Python environments where file copying breaks because `os.splice` is not available.

Some Python versions and platforms do not expose `os.splice`. Code that assumes it exists can fail before it even gets to the boring part: copying bytes from one file to another. `copy-fail` exists for exactly that situation.

It gives you a simple file-copy fallback that works across Python versions where the original `os.splice`-based approach fails.

## Why

On some systems, Python does not provide:

```python
os.splice
```

When a script or library depends on that API, the result is usually an error like:

```text
AttributeError: module 'os' has no attribute 'splice'
```

That is annoying, especially when all you wanted was a reliable copy operation.

`copy-fail` avoids that problem by using a portable copy strategy instead of depending on `os.splice`.

## Features

- works on Python versions where `os.splice` is missing
- does not require Linux-only syscall support
- avoids platform-specific copy assumptions
- keeps file copying boring, predictable, and reliable
- useful as a quick replacement when existing copy logic fails

## Installation

Download or copy the `copy-fail` file into your project.

If the file is in your home directory, you can run it directly from there:

```bash
python ~/copy-fail
```

Or make it executable:

```bash
chmod +x ~/copy-fail
~/copy-fail
```

## Usage

Basic usage:

```bash
python ~/copy-fail source_file destination_file
```

Example:

```bash
python ~/copy-fail ./input.dat ./backup/input.dat
```

If you made the file executable:

```bash
~/copy-fail ./input.dat ./backup/input.dat
```

## What It Fixes

Use this when Python code fails because it expects `os.splice` to exist.

Typical broken pattern:

```python
import os

os.splice(...)
```

Portable idea:

```python
with open(source, "rb") as src:
    with open(destination, "wb") as dst:
        while chunk := src.read(1024 * 1024):
            dst.write(chunk)
```

`copy-fail` follows the practical idea: read bytes, write bytes, finish the job.

## Compatibility

`copy-fail` is intended for Python environments where `os.splice` is unavailable or unreliable.

It should work with normal Python installations as long as standard file I/O is available.

## When To Use This

Use `copy-fail` if:

- your script crashes with `AttributeError: module 'os' has no attribute 'splice'`
- you need a copy command that works on more Python/platform combinations
- you want a tiny fallback instead of debugging platform-specific syscall behavior
- you need something simple that just copies the file

## When Not To Use This

Do not use this as a replacement for specialized high-performance file transfer tools when you specifically need kernel-level optimizations.

This script is built for compatibility first.

## License

Use it, modify it, break it, fix it, ship it.

Add a formal license file if you plan to publish the repository seriously.

## Author

Made because Python should copy files without turning a missing syscall into a whole side quest.
