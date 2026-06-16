# dangdang

Dangdang books and retail CLI

`dangdang` is a single pure-Go binary. It reads public dangdang data
over plain HTTPS, shapes it into clean records, and prints output that pipes
into the rest of your tools. No API key, nothing to run alongside it.

The same package is also a [resource-URI driver](#use-it-as-a-resource-uri-driver),
so a host program like [ant](https://github.com/tamnd/ant) can address
dangdang as `dangdang://` URIs.

## Install

```bash
go install github.com/tamnd/dangdang-cli/cmd/dangdang@latest
```

Or grab a prebuilt binary from the [releases](https://github.com/tamnd/dangdang-cli/releases), or run
the container image:

```bash
docker run --rm ghcr.io/tamnd/dangdang:latest --help
```

## Usage

```bash
dangdang page <path>                      # fetch one page as a record
dangdang page <path> -o json              # as JSON, ready for jq
dangdang page <path> --template '{{.Body}}'  # just the readable body text
dangdang links <path>                     # the pages it links to, one per line
dangdang --help                           # the whole command tree
```

Every command shares one output contract: `-o table|json|jsonl|csv|tsv|url|raw`,
`--fields` to pick columns, `--template` for a custom line, and `-n` to limit.
The default adapts to where output goes (a table on a terminal, JSONL in a
pipe), so the same command reads well by hand and parses cleanly downstream.

This is a fresh scaffold. It ships one example resource type, `page`, wired end
to end. Model the real dangdang records in `dangdang/` and declare their
operations in `dangdang/domain.go`; each one becomes a command, an HTTP
route, and an MCP tool at once.

## Serve it

The same operations are available over HTTP and as an MCP tool set for agents,
with no extra code:

```bash
dangdang serve --addr :7777    # GET /v1/page/<path>  returns NDJSON
dangdang mcp                   # speak MCP over stdio
```

## Use it as a resource-URI driver

`dangdang` registers a `dangdang` domain the way a program registers a
database driver with `database/sql`. A host enables it with one blank import:

```go
import _ "github.com/tamnd/dangdang-cli/dangdang"
```

Then [ant](https://github.com/tamnd/ant) (or any program that links the package)
dereferences `dangdang://` URIs without knowing anything about dangdang:

```bash
ant get dangdang://page/<path>   # fetch the record
ant cat dangdang://page/<path>   # just the body text
ant ls  dangdang://page/<path>   # the pages it links to, each addressable
ant url dangdang://page/<path>   # the live https URL
```

## Development

```
cmd/dangdang/   thin main: hands cli.NewApp to kit.Run
cli/                 assembles the kit App from the dangdang domain
dangdang/                the library: HTTP client, data models, and domain.go (the driver)
docs/                tago documentation site
```

```bash
make build      # ./bin/dangdang
make test       # go test ./...
make vet        # go vet ./...
```

## Releasing

Push a version tag and GitHub Actions runs GoReleaser, which builds the
archives, Linux packages, the multi-arch GHCR image, checksums, SBOMs, and a
cosign signature:

```bash
git tag v0.1.0
git push --tags
```

The Homebrew and Scoop steps self-disable until their tokens exist, so the first
release works with no extra secrets.

## License

Apache-2.0. See [LICENSE](LICENSE).
