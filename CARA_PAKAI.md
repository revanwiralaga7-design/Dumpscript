# Dex Dump — Cara Pakai

File: **`dex_dump.lua`** (Dex Explorer asli + fitur Dump JSON)

## Fitur yang ditambahkan

1. **Tombol `Dump`** di toolbar Explorer (sebelah kanan search bar) — langsung dump seluruh game
2. **Menu klik kanan** di Explorer:
   - **Dump Game to JSON** — dump semua instance dari `game`
   - **Dump Selection to JSON** — dump cuma instance yang lo select (bisa lebih dari satu)

## Isi dump (JSON)

```json
{
  "meta":      { placeId, jobId, gameName, timestamp, executor, mode },
  "summary":   { InstanceCount, ScriptCount, RemoteCount, Remotes[], Scripts[] },
  "instances": [
    {
      "path": "Game.ReplicatedStorage.Remotes.Hit",
      "class": "RemoteEvent",
      "name": "Hit",
      "parentPath": "...",
      "properties": { ... },       // semua properti terbaca (full)
      "attributes": { ... },       // kalau ada attributes
      "source": "..."              // source/decompile script (kalau executor support)
    }
  ]
}
```

- `summary.Remotes` → daftar cepat semua RemoteEvent/RemoteFunction (target audit keamanan)
- `summary.Scripts` → daftar semua script + status decompile-nya

## Lokasi file output

Tulis ke folder (via `writefile` executor lo):

```
dex/dump/<PlaceId>_<mode>_<tanggal_waktu>.json
```

Contoh: `dex/dump/123456789_game_20261202_153000.json`

### Di HP (Android executor)

Folder relatif `dex/dump/` ada di **workspace folder executor lo**, biasanya:

- `Android/data/<package_executor>/files/...`
- atau folder `delta/`, `fluxus/`, `cell`, dll. tergantung executor

Cara cepat: abisin dump, terus cek **notification** yang muncul (judul "Dex Dump") — path lengkapnya ke-print juga di console/executor log.

## Workflow testing keamanan map lo

1. Load `dex_dump.lua` di executor, jalanin di **map lo sendiri**
2. Klik **Dump** (atau klik kanan → Dump Game to JSON)
3. Tunggu sampe notif "Saved ..." muncul
4. Ambil file `.json` dari folder `dex/dump/`
5. **Zip** file-nya
6. Upload ke AI (gw / chat lain) dengan prompt:

> "Ini dump lengkap DataModel game Roblox gw. Audit keamanan:
> 1. Remote mana yang gak validasi server-side?
> 2. Script mana yang nyimpen secret/key di source?
> 3. Struktur mana yang replicate ke client tapi harusnya server-only?
> 4. Rekomendasi perbaikan."

## Anti-freeze (build terbaru)

Dump versi lama nge-block render thread (baca semua properti + decompile + bikin 1 string JSON raksasa) → game freeze, maksa relog. Versi sekarang:

| Masalah lama | Solusi |
|---|---|
| Baca properti semua instance tanpa jeda | **Time-sliced yield** — berhenti ~12ms tiap frame, tombol nunjukin progress angka count |
| Nama properti di-walk API berulang per instance | **Cache per class** (`classPropNameCache`) |
| Decompile numpuk jadi satu frame | Yield **sebelum & sesudah** tiap decompile |
| 1 string JSON raksasa di memori | **Streaming** — tulis header, `appendfile` tiap ~64KB, tutup di akhir |
| Gak ada `appendfile` | Fallback nimbun chunk + yield tiap 40 chunk, tulis sekali di akhir |

### Kalau masih kerasa berat

1. **Jangan switch server / respawn** pas dump jalan — biarin sampe notif "Saved ..."
2. Tombol toolbar nunjukin progress (`...` → angka count → `OK`) — selama angkanya naik, aman
3. Peta super gede → pakai **klik kanan → Dump Selection** dulu buat area penting (remotes/scripts), bukan full game
4. Hitch kecil sesekali pas decompile itu normal (decompile emang berat di executor) — yang bahaya kalau **freeze total**, itu udah gak kejadian di build ini
5. Kalau file `dex/dump/*.json` ketutup gak sempurna (dump ke-interupsi), dump ulang aja — file lama boleh dihapus

## Catatan teknis

- Butuh `writefile` + `makefolder` (wajib); `appendfile` optional (lebih hemat memori kalau ada)
- Decompile source butuh `decompile` (kalau gak ada, fallback ke properti `Source` kalau kebaca)
- **Cuma dipake di game/map yang punya izin** (map lo buat audit sendiri)

## Validasi

- `luau-compile` → **COMPILE OK**
- JSON encoder → tested valid (escape quote, newline, tab, array vs object, empty table)
- Streaming pattern → tested valid (header + append batches + summary close)
