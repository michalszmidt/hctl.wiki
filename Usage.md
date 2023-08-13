## Options
For now, only domain subcommand is avaliable

```bash
# hctl --help
Ultimate hostlist tool

Usage: hctl <COMMAND>

Commands:
  domain, -D, --domain  Manipulate on domains
  help                  Print this message or the help of the given subcommand(s)

Options:
  -h, --help     Print help
  -V, --version  Print version

```

`domain` subcommand is used to manipulate hostlists containing only domains.

```bash

# hctl -D -h
Manipulate on domains

Usage: hctl {domain|--domain|-D} [OPTIONS]

Options:
  -p, --path <path>          Path to file to be read [path without quotes]
  -o, --out <out>            Path to the out file [stdout/path without quotes]
  -z, --optimize <optimize>  Optimize for memory or speed, default: memory [memory/speed]
  -c, --config <config>      Path to config [without qoutes]
  -m, --mode <mode>          Process single or multiple lists [single/folder/config]
  -i, --intro <intro>        Whether append intro "Assembled From:..." to out file from config [true/false]
  -r, --rejected <rejected>  Whether save rejected to ./rejected.txt [true/false]
  -f, --format <format>      Type of out format [dnsmasq/loopback/empty/linewise/bind/snort/unbound/machosts/hostperm1/junkbuster/littlesnitch/pdnsd]
  -h, --help                 Print help
```

- `mode` selects if only one list / folder of lists / config that contains enumerated url will be processed.
- `optimize` modes differs in that way, that if memory is used, then file is lazy-read linewise and processed. Speed, reads whole file into memory and parallel process records. 
- `intro` appends below text in the beginning:
```text
# This hostlist was assembled
# Using https://github.com/michalszmidt/hctl by Michał Szmidt
# From other lists:
#     - https://...
#     - https://...
```
- `rejected` are lines caught by filters, they can be collected and saved.

## Examples

- `hctl -D -p /path/to/dirty_list.txt -o ./out.txt -m single -z speed -i yes -r yes` - will read single list optimized for speed, will append intro and save rejected and out in the running dir.
- `hctl -D -p /path/to/dirty_lists -o ./out.txt -m multiple` - will read folder of lists optimized for memory without saving rejected.
- `hctl -D -c /path/to/config/hctl.yml -o ./out.txt -m config` - will read folder of lists optimized for memory without saving rejected.
