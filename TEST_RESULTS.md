# Test results — The Friday Ship Lie-Off

Run nyata 7 Des 2026 (WIB), Node tanpa dependensi, dari direktori paket.

## Run 1 + run 2 (determinisme)

```sh
MAKEFUN_OUTPUT_DIR=/tmp/friday-a node main.ts
MAKEFUN_OUTPUT_DIR=/tmp/friday-b node main.ts
cmp /tmp/friday-a/entry.txt /tmp/friday-b/entry.txt   # CMP_DETERMINISTIC_OK
cmp /tmp/friday-a/entry.txt entry.txt                 # CMP_ENTRY_OK
```

Output kedua run identik:

```
I'm ready to ship Friday. Omar needs 500 users to reproduce the crash; we have 501 paying customers. That's 500 free QA engineers.
```

## Gate

- Karakter (code point): **130** — di dalam gate 1–140
- Byte `entry.txt`: 131 (130 karakter + newline penutup)
- Baris: tepat 1, bukan whitespace saja, tanpa spasi ganda
- `.makefun/owner.json`: tepat **58 byte**
- Validasi internal `main.ts` (gate, satu baris, veto klise, read-back
  byte-identik) lolos di kedua run, exit 0

## Judge (gpt-6.1-sol Mode MAX)

8 kandidat: 68 / 58 / 51 / 67 / 78 / 85 / 73 / 87. Revisi pemenang yang
dikirim: **89/100**. Skor jujur apa adanya.
