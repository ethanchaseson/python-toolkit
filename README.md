# Pentest Toolkit — CIDR Scanning & Segmentation Mapper

Short: Tools to enumerate hosts in CIDR ranges, perform safe reachability and TCP checks, integrate with `nmap`, and build simple segmentation diagrams.

## Features
- Enumerate IPs from CIDR ranges (IPv4/IPv6)
- Async ping sweeps and TCP connect checks
- Lightweight TCP port scanner
- Nmap wrapper for richer scans + XML parsing
- Network segmentation model and Graphviz diagram export
- Dockerized for consistent runs

## Quickstart
1. `git clone ... && cd pentest-toolkit`
2. `docker build -t pentool .`
3. `docker run --rm -v $(pwd)/examples:/out pentool python3 -m tools.cidr_enum 10.0.0.0/24 --output /out/hosts.csv`

(See `examples/sample_run.sh` for full example)

## Usage & Inputs
... (detailed per-tool usage below) ...

## Legal & Ethics
(see above)
