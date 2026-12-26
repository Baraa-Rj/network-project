# Tiny Web Server

**An HTTP server written directly on TCP sockets, in one Python file.** It reads the request line, picks a file and writes the response by hand, headers included.

![Python 3](https://img.shields.io/badge/python-3-3776AB?logo=python&logoColor=white)
![Dependencies: none](https://img.shields.io/badge/dependencies-none-2ea44f)

```bash
git clone https://github.com/Baraa-Rj/network-project
cd network-project
python3 main.py
```

Then open <http://localhost:6060>.

| Path | Response |
|---|---|
| `/`, `/en`, `/index.html` | The English page |
| `/ar` | The Arabic page |
| `/so`, `/itc` | `307 Temporary Redirect` to Stack Overflow or the Birzeit University IT centre |
| any other file name | That file, with its content type |
| a missing file | `404 Not Found` |

## What it shows

The interesting part is what a framework normally hides: splitting the request line, decoding the path and the query string, choosing a status code, and leaving the blank line that separates headers from the body. All of it is in [`main.py`](main.py).

## Limitations

For learning only, never for the open internet. It serves one request at a time and does not stop a path from leaving its folder. `/display-image` sends the wrong content type.

Course project for ENCS3320, Computer Networks, at Birzeit University.
