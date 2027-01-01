# swurl

curl in Swift: the same command line, output, messages, and exit codes for HTTP and HTTPS. Everything from the TLS handshake
to the decompressors is written in Swift, and it takes less of the processor than curl does.

- **HTTP/1.1, HTTP/2, and HTTP/3**, over TLS 1.3 and 1.2 and over QUIC.
- **curl's options**: about everything that has to do with HTTP, from `-L` and `-F` to `--retry`, `-K`, and `-w`. One that swurl
  doesn't have is refused, never ignored.
- **gzip, Brotli, and Zstandard**, cookies, proxies, client certificates, HSTS, revocation lists, and many transfers at once (`-Z`).
- **No C libraries**: no libcurl, OpenSSL, nghttp2, or zlib in it, and nothing to install beside it.

Requires macOS 27 or later on Apple silicon.

## Install

With [Homebrew](https://brew.sh):

```sh
brew install --cask jshier/tap/swurl
```

`brew upgrade --cask swurl` brings the next version.

Or download `swurl-VERSION.zip` from [Releases](https://github.com/jshier/swurl/releases) and put `swurl` in a folder of your `PATH`. It's
signed with a Developer ID and notarized by Apple, which macOS checks online the first time it runs. The cask also installs
completions for bash, zsh, and fish; the zip has them in `completions`.

## Use

```sh
swurl https://example.com
swurl -sSL --compressed -o page.html https://example.com
swurl --json '{"a": 1}' http://localhost:8080/post
swurl --http3 -I https://cloudflare.com
swurl --help
```

## Speed

Against macOS's curl and Homebrew's, from a local server to the same Mac, which shows what the program costs and not what a
network allows. Seconds on an M3 Ultra, the fastest in bold; where there are two figures, the second is processor time:

| | swurl | curl (macOS) | curl (Homebrew) |
|---|---:|---:|---:|
| A small page, HTTP/2 | **0.009** | 0.012 | 0.016 |
| 100 small pages over one connection, HTTP/2 | **0.016** | 0.025 | 0.029 |
| 1 GB over TLS 1.3 to a file | **0.53**, 0.24 | 6.15, 6.12 | 0.63, 0.60 |
| 1 GB over HTTP/3 to a file | **1.01**, 0.35 | – | 1.24, 1.05 |
| 1 GB uploaded over TLS 1.3 | **0.47**, 0.24 | 7.42, 7.19 | 0.52, 0.41 |
| 100 MB of gzip, decoded | **0.10**, 0.09 | 0.19, 0.18 | 0.20, 0.18 |

All three use AES-128-GCM in the TLS rows. Left to itself, macOS's curl chooses ChaCha20-Poly1305, which suits it better: 1 GB in 2.3 s.

## What differs from curl

- It does HTTP and HTTPS only.
- `~/.curlrc` isn't read; `-K FILE` reads one.
- Of TLS 1.2 only what's still safe is spoken: ECDHE with AES-GCM or ChaCha20-Poly1305. Older servers are refused.
- The trusted roots are macOS's, unless `--cacert`, `--capath`, or the usual environment variables name others.
- HTTP/3 doesn't go through proxies.
- NTLM and Negotiate aren't there. Basic, Digest, bearer tokens, and `--aws-sigv4` are.

swurl isn't connected with the curl project, whose program and documentation it follows.
