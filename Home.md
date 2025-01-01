
## Installation

Just run:
``` bash
go install github.com/oesand/go-enumer
```

Or you can download a release directly from [github](https://github.com/oesand/go-enumer/releases).

## Adding it to your project

### Using go generate

1. Add a go:generate line to your file like so... `//go:generate go-enumer gen`
1. Run go generate like so `go generate ./...`

### Supported generations

- [[Enum|Enum]]
- Struct
  - [[Builder|Struct:builder]]

### Package includes
- [Interfaces of generated classes](https://github.com/oesand/go-enumer/tree/main/ifaces)
- [Cases converter](https://github.com/oesand/go-enumer/tree/main/cases)