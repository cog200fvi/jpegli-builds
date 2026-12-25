# jpegli-builds

Windows x64 builds of `cjpegli` and `djpegli` from [google/jpegli](https://github.com/google/jpegli).

A scheduled workflow checks upstream daily and publishes a new release when `main` moves. Versions are `<commit date>-<short sha>`, e.g. `20261118-c7d342c`. Binaries are statically linked; each release zip contains `cjpegli.exe`, `djpegli.exe` and license files.
