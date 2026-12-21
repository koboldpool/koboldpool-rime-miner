# koboldpool-rime-miner

CPU miner for **Rime (RIME) T0 testnet** on [Kobold Pool](https://koboldpool.com/rime/).

**Testnet only: test coins, no value, no payouts.** The T0 network may be reset.

Binaries only (closed source). Linux x86-64 and Windows x86-64.

## Mine

You need a Rime T0 address (`trime1...`) from the Rime wallet.

```
koboldpool-rime-miner -u trime1YOURADDRESS.rig1 -o rime.koboldpool.com:4300 -t 8
```

- `4300` = PPLNS, `4310` = solo
- `-t` = CPU threads (default: all)
- Needs about 2.5 GB free RAM (or `--light`: 256 MB, much slower)

On Windows, run `koboldpool-rime-miner.exe` the same way from a terminal.
Antivirus may flag it, like most miners.

## Check the download

Compare with `SHA256SUMS` on the release page:

- Linux: `sha256sum -c SHA256SUMS`
- Windows: `certutil -hashfile koboldpool-rime-miner-0.1.0-windows-x86_64.zip SHA256`
