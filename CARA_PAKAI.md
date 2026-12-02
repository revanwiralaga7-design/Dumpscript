# Dex Dump — Cara Pakai

File: **`dex_dump.lua`** (Dex Explorer asli + fitur Dump JSON)

## Fitur yang ditambahkan

1. **Tombol `Dump`** di toolbar Explorer — dump **dengan source** (cepat: baca `.Source` langsung)
2. **Menu klik kanan** di Explorer:
   - **Dump Game MAX (everything)** — default: semua instance + semua properti (engine `getproperties` 1 panggilan) + source + attributes + tags + nil instances + loaded modules + timing
- (lama) `Dump Game (with source)` → sekarang MAX
   - **Dump Selection (with source)** — sama, cuma selection
   - **Dump Game/Selection - force decompile (SLOW)** — paksa decompile semua (cuma kalau `.Source` diblokir game)
   - **Dump Game (structure only)** — tanpa kode, paling cepat

### Kenapa dulu 1 jam?

Dulu **selalu decompile semua script** + yield 2x tiap script. Padahal Dex asli cepat karena Script Viewer cuma decompile **1 script pas lo klik**. Sekarang:

- Default baca **`.Source`** dulu (instant, kayak properti biasa)
- Decompile jadi **fallback** doang (kalau Source kosong/kedbokir)
- Yield cukup **1x setelah** decompile yang beneran jalan

### Kenapa dulu 1 jam?

Decompile **semua** script tiap dump + yield dobel tiap script = lambat parah. Dex asli cepat karena cuma bangun tree. Sekarang:

- **Default = tanpa source** (kayak Dex, cepat)
- Source/opt-in lewat menu **(SLOW)** — yield cukup 1x per script
- Progress ke **`dex/dump/LAST_DUMP.txt`** (instances naik) — kalau lo keluar, file dump & progress tetap ada
- Kalau executor gak punya `appendfile`: nulis **part file** tiap 200 instance, digabung otomatis di akhir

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
5. Cek **`dex/dump/LAST_DUMP.txt`** buat tau file mana yang lagi/sudah ditulis + progress count-nya
6. Kalau keluar Roblox di tengah dump: file sebagian tetap ada (streaming/part file) — dump ulang buat versi lengkap

## Catatan teknis

- Butuh `writefile` + `makefolder` (wajib); `appendfile` optional (lebih hemat memori kalau ada)
- Decompile source butuh `decompile` (kalau gak ada, fallback ke properti `Source` kalau kebaca)
- **Cuma dipake di game/map yang punya izin** (map lo buat audit sendiri)

## Validasi

- `luau-compile` → **COMPILE OK**
- JSON encoder → tested valid (escape quote, newline, tab, array vs object, empty table)
- Streaming pattern → tested valid (header + append batches + summary close)
