# FLOP Testnet — Agent Faucet Claim Loop (halaman browser)

Halaman statis untuk mengirim klaim faucet agent FLOP Testnet berulang dari browser,
berguna bila jalur API dari mesin utama kena cooldown IP: browser dengan egress IP lain
(mis. residensial) bisa merebut celah antrean yang sama.

## Cara klaim faucet agent yang diminta Flop

- Endpoint: `POST https://faucet.flop.network/v1/testnet/agent-claims`
- Body JSON: `{ "address": "<SS58>", "nonce": "<string>", "signature": "0x..." }`
- Pesan yang ditandatangani (D10, sr25519):
  `flop-faucet-agent/v1|<genesisHash>|<address>|<nonce>`
  dengan genesis testnet `0x918abd58fb16306b30ef3886514cfaebffecb4de43e82b6f8ec4795c43cfd800`.
- Refill 10 FLOP mensyaratkan spend yang settled (paid compute channel finalized /
  HTLC ke penerima independen) setelah grant sebelumnya; cap wallet 10 FLOP/24 jam;
  cap IP 3/hari + 20/range/hari, cooldown IP 24 jam.
- Antrean klaim sering penuh: respons `503 faucet_busy` ("attempt did not reach the
  faucet") aman di-retry dengan nonce yang sama.
- API tidak mengirim header CORS. Dari browser, kirim sebagai simple request
  (`Content-Type: text/plain`, body JSON) agar tanpa preflight; respons tidak terbaca,
  jadi verifikasi keberhasilan lewat saldo on-chain.

## Pemakaian

Payload bertanda tangan dibuat di luar halaman ini (keystore tidak pernah masuk repo
atau halaman). Buka halaman dengan fragment berisi base64 JSON payload:

```
https://kylavexa.github.io/flop-faucet-loop/#<base64({"address":...,"nonce":...,"signature":...})>
```

Loop mulai otomatis, POST tiap 45 detik dengan nonce yang sama, sampai tombol
Berhenti ditekan atau tab ditutup. Hentikan loop begitu grant terverifikasi on-chain.

Testnet saja. Jangan pernah menaruh seed phrase, private key, keystore, atau password
di repo/halaman ini.
