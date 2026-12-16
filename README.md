# pdf2html

pdf2html converts digitally born PDF files into semantic HTML5. This repository distributes the prebuilt binaries. The source code is not published here.

The builds are free to use. No source code is included.

## Downloads

Stable releases are published on the [Releases](https://github.com/rpdg/pdf2html/releases) page. Prerelease builds are not published here.

| Platform | Archive |
| --- | --- |
| Linux x86_64 | `pdf2html-x86_64-unknown-linux-gnu.tar.gz` |
| Windows x86_64 | `pdf2html-x86_64-pc-windows-msvc.zip` |
| macOS Apple Silicon | `pdf2html-aarch64-apple-darwin.tar.gz` |

Each archive contains:

- `pdf2html-cli` (Windows: `pdf2html-cli.exe`), the command-line converter
- `pdf2html-worker` (Windows: `pdf2html-worker.exe`), used when conversion runs in a separate process
- The PDFium library required at runtime: `libpdfium.so` on Linux, `pdfium.dll` on Windows, and `libpdfium.dylib` on macOS Apple Silicon
- `pdfium-licenses/`, the PDFium license files
- A launcher that points PDFium at the extracted directory: `pdf2html` on Linux and macOS, `pdf2html.cmd` on Windows
- `README.md`, an English guide for end users

## Linux

```console
tar -xzf pdf2html-x86_64-unknown-linux-gnu.tar.gz
./pdf2html-x86_64-unknown-linux-gnu/pdf2html input.pdf
./pdf2html-x86_64-unknown-linux-gnu/pdf2html -o out.html input.pdf
```

## macOS (Apple Silicon)

```console
tar -xzf pdf2html-aarch64-apple-darwin.tar.gz
./pdf2html-aarch64-apple-darwin/pdf2html input.pdf
./pdf2html-aarch64-apple-darwin/pdf2html -o out.html input.pdf
```

macOS may block the first launch of a program downloaded from the internet because this build is not signed or notarized. If that happens, allow the program in System Settings, under Privacy & Security, and open it again.

## Windows

```console
pdf2html-x86_64-pc-windows-msvc\pdf2html.cmd input.pdf
pdf2html-x86_64-pc-windows-msvc\pdf2html.cmd -o out.html input.pdf
```

## PDFium library

The launchers set `PDFIUM_LIB_DIR` to the directory that contains the extracted files. If you run `pdf2html-cli` directly, set `PDFIUM_LIB_DIR` to that directory yourself. On Linux and macOS, placing the PDFium library next to the executable is not enough.

## Command-line notes

- With no `-o`, HTML is written to standard output.
- `-o out.html` writes the HTML file.
- Pass `-` as the input to read a PDF from standard input.
- There is no plaintext `--password` option. Use `--password-env` or `--password-file`.
- Run the launcher with `-h` for the full option list.

Exit codes:

- `0`: success
- `1`: document, I/O, resource, or timeout error
- `2`: argument or configuration error
- `3`: wrong password
- `4`: strict-mode violation
