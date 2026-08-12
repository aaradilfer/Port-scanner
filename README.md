# Port-scanner
A loud basic port scanner to chek how the machines respond

# LoudScanner

A high-concurrency TCP port scanner designed for **testing your own IDS/IPS**.
It deliberately generates noisy, fast traffic so you can verify that your
intrusion detection systems actually catch port-scanning activity.

This tool is for scanning systems you own or have explicit written permission to test. Unauthorized scanning is illegal in most jurisdictions and can get your access revoked.

## Why this exists

When you're hardening your own network, you need to know what your IDS
actually catches. A loud scanner establishes a baseline: if your Snort or
Suricata doesn't flag this obvious, fast scan, your rules have a gap.

Pair it with a slow, rate-limited scanner to test the *other* end — whether
your IDS catches low-and-slow activity too.

## Features

- High concurrency (default 500 threads) for fast, noisy scans
- Short timeouts (default 0.3s) to maximize probe rate
- Configurable port ranges
- Reports open ports and total scan time

## Requirements

- Python 3.6+
- No external dependencies (standard library only)
