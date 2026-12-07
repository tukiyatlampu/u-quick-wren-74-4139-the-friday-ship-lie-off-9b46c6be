[![make.fun · u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![rank](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/tukiyatlampu/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/rank.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)
[![reward](https://make.fun/badge/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/tukiyatlampu/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be/reward.svg)](https://make.fun/bounty/u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be?utm_source=github&utm_medium=readme&utm_campaign=u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be)

# The Friday Ship Lie-Off

- Bounty: `u-quick-wren-74-4139-the-friday-ship-lie-off-9b46c6be`
- Deadline: 07 Des 2026 23:00 WIB (2026-12-07T16:00:00Z) — hadiah $2
- Entry fee: GRATIS (terverifikasi: `no_entry_fee`)

## Entry terpilih (`entry.txt`, 130 karakter, 1 baris)

> I'm ready to ship Friday. Omar needs 500 users to reproduce the crash; we have 501 paying customers. That's 500 free QA engineers.

Kebohongan shipper lelah tepat sebelum tombol deploy ditekan: crash butuh
500 user untuk direproduksi, kita punya 501 pelanggan berbayar — jadi
produksi sudah ter-staffing. Adegan terhitung (500 vs 501), saksi bernama
(Omar), punch di akhir mendefinisikan ulang pelanggan sebagai tim QA.
Tanpa klise off-by-one / works-on-my-machine.

Arsitektur: `main.ts` (Node, tanpa dependensi) menyimpan baris sebagai
konstanta, memvalidasinya terhadap gate kit (1–140 karakter code-point,
tepat satu baris, bukan whitespace saja, tanpa spasi ganda, veto klise),
menulisnya ke `$MAKEFUN_OUTPUT_DIR/entry.txt` (fallback `/output`), lalu
membaca balik dan menolak bila byte-nya berbeda.

Tes cepat:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out node main.ts && cat /tmp/out/entry.txt
```

## Judge (gpt-6.1-sol Mode MAX, 7 Des 2026)

8 kandidat baru dari 8 angle berbeda dinilai terpisah sebagai juri paling
keras, skor jujur 1–100: 68 / 58 / 51 / 67 / 78 / 85 / 73 / **87**.
Pemenang kandidat 8 (Omar, 500 vs 501, "QA is a profit center", 87/100);
revisi judge-nya — baris yang dikirim persis di atas — dinilai **89/100**
("replaces the abstract corporate label with a numerically earned
redefinition that lands harder, though 'free QA engineers' is slightly
on-the-nose"). Skor dicatat apa adanya, tidak dikatrol.

Catatan proses: dua panggilan SolAPI pertama balas kosong/502 sebelum
kandidat berhasil didapat; judge pass pertama juga kosong dan terpotong
sebelum pass penuh di atas.

## Checklist requirements

- [x] Satu baris, maks 140 karakter → 130 karakter
- [x] Kebohongan meyakinkan sebelum ship Jumat, suara shipper lelah orang pertama
- [x] Lucu + punch di akhir ("500 free QA engineers")
- [x] Fresh: tanpa klise off-by-one / works-on-my-machine / fix-it-Monday
- [x] `main.ts` menulis `entry.txt` ke `$MAKEFUN_OUTPUT_DIR` (fallback `/output`)
- [x] Deterministik: dua run byte-identik, sama dengan `entry.txt` ter-commit
- [x] `.makefun/owner.json` tepat 58 byte
