# mingw-cross

This is a simple and lightweight project for making a cross-compilation
toolchain with the GCC compiler and the MinGW-w64 library.

These [ready-to-use](https://github.com/Matrix3600/mingw-cross/releases) toolchains run on:

- Linux x86-64
- Linux ARM64

## Supported targets (Windows)

| Target                                  | GCC    | Binutils | MinGW-w64 |
|-----------------------------------------|:------:|:--------:|:---------:|
| aarch64-w64-mingw32 (armv8.1 or higher) | 16.2.0 | 2.47     | 14.0.0    |
| i686-w64-mingw32                        | 16.2.0 | 2.47     | 14.0.0    |
| x86_64-w64-mingw32                      | 16.2.0 | 2.47     | 14.0.0    |

## How to use

Download the tarball from the [release page](https://github.com/Matrix3600/mingw-cross/releases).
Choose the one that corresponds to the `host` system on which the toolchain will run, and the `target` for which you want to generate executables (from the list above).

The tarball names are `<host>.<target>.tar.xz` for Linux.

Extract the tarball to `/opt/x-tools`:
```
sudo mkdir -p /opt/x-tools
sudo tar -xf <host>.<target>.tar.xz -C /opt/x-tools

export PATH="/opt/x-tools/<target>/bin:$PATH"
<target>-gcc hello.c -o hello
```

## How to build

To build for your machine's architecture:
```
scripts/make <target>
```

## License

MIT

## Acknowledgements

We would like to express our gratitude to the following individuals and projects:

- [cross-tools](https://github.com/cross-tools)
- [crosstool-ng](https://github.com/crosstool-ng/crosstool-ng)
- [mingw-w64](https://www.mingw-w64.org)
