# Parabible sample artifacts

Run the [Parabible](https://parabible.com) API server locally with three
biblical texts, three lexicons and the indexes for searching them. The
compiled files are ready to use without running the data pipeline.

**Read [NOTICE.md](NOTICE.md) before using or redistributing the sample.**
The works have different licences. Some restrict commercial use or require
sharing adaptations under the same terms. The notice also identifies material
whose redistribution terms still need confirmation.

## What’s in sample-v1

| Text | Edition ID |
| --- | --- |
| Hebrew Bible (BHSA) | `bible.bhsa` |
| SBL Greek New Testament | `bible.sblgnt` |
| Berean Standard Bible | `bible.bsb` |

The sample also includes Brown–Driver–Briggs and the UBS Hebrew and Greek
dictionaries. The [manifest](MANIFEST.json) lists the indexed features
and counts. This snapshot uses artifact schema **3** and data from
11 December 2026.

## Download and verify

Look for `parabible-sample-artifacts.tar.zst` under
[Releases](https://github.com/parabible/artifacts/releases). The tag and
GitHub’s automatic source archives contain only the documentation, manifest
and checksum. The data is a separate release asset, about 62 MiB compressed
and 529 MiB unpacked.

Once the asset is available, run these commands in a fresh directory on Linux
with curl, GNU tar, zstd and sha256sum installed.

```sh
curl -fLO https://github.com/parabible/artifacts/releases/download/sample-v1/parabible-sample-artifacts.tar.zst
curl -fLO https://raw.githubusercontent.com/parabible/artifacts/sample-v1/SHA256SUMS
sha256sum -c SHA256SUMS && tar --zstd -xf parabible-sample-artifacts.tar.zst
```

The [SHA256SUMS](SHA256SUMS) file identifies the exact archive for this
version. Use the version expected by your server checkout.

## Start the server

From the directory where you unpacked the sample, set the artifact path,
then change into the Parabible server source directory.

```sh
export ARTIFACT_DIR="$PWD/artifacts-sample"
cd /path/to/server
HOST=127.0.0.1 cargo run --release --locked
```

Once the server is listening, open [Swagger UI](http://localhost:3000/swagger-ui)
or read John 1 in Greek and English from a second terminal.

```sh
curl 'http://localhost:3000/v1/text?ref=JHN%201&editions=bible.sblgnt,bible.bsb'
```

The server memory-maps these files. Stop it before replacing them, or
unpack a new release into a different directory and restart with the new path.
