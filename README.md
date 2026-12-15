# pdf2html

pdf2html converts digitally born PDF files into semantic HTML5. This repository distributes the prebuilt binaries. The source code is not published here.

The builds are free to use. No source code is included.

## Downloads

Get the archives from the [Releases](https://github.com/rpdg/pdf2html/releases) page.

| Platform | Archive |
| --- | --- |
| Linux x86_64 | `pdf2html-x86_64-unknown-linux-gnu.tar.gz` |
| Windows x86_64 | `pdf2html-x86_64-pc-windows-msvc.zip` |

Each archive contains:

- `pdf2html-cli` (Windows: `pdf2html-cli.exe`), the command-line converter, with subprocess mode enabled
- `pdf2html-worker` (Windows: `pdf2html-worker.exe`), used when conversion runs in a separate process
- The matching PDFium shared library, chromium/8179: `libpdfium.so` on Linux, `pdfium.dll` on Windows
- `pdfium-licenses/`, the PDFium license files
- A launcher that points PDFium at the extracted directory: `pdf2html` on Linux, `pdf2html.cmd` on Windows

The `README.md` inside the archives is the developer README from the build and is written in Chinese. Use this page for download and usage instructions.

## Linux

```console
tar -xzf pdf2html-x86_64-unknown-linux-gnu.tar.gz
./pdf2html-x86_64-unknown-linux-gnu/pdf2html input.pdf
./pdf2html-x86_64-unknown-linux-gnu/pdf2html -o out.html input.pdf
```

To run conversion in the worker process:

```console
./pdf2html-x86_64-unknown-linux-gnu/pdf2html --worker-bin ./pdf2html-x86_64-unknown-linux-gnu/pdf2html-worker input.pdf
```

## Windows

```console
pdf2html-x86_64-pc-windows-msvc\pdf2html.cmd input.pdf
pdf2html-x86_64-pc-windows-msvc\pdf2html.cmd -o out.html input.pdf
```

## PDFium library

The launchers set `PDFIUM_LIB_DIR` to the directory that contains the extracted files. If you run `pdf2html-cli` directly, set `PDFIUM_LIB_DIR` to that directory yourself. On Linux, placing `libpdfium.so` next to the executable is not enough.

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
