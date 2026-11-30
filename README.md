# tlak-ig

Fronta príspevkov pre Instagram [@tlakapp.eu](https://www.instagram.com/tlakapp.eu/).

- `queue.json` – zoznam príspevkov. Cloud Function `igPublisher` (repo `AmoChov/tlak-app`, `functions/src/ig_publisher.ts`)
  ho číta každých 15 minút a zverejní príspevky, ktorým nastal čas.
- `RRRR-wTT/` – obrázky a videá jedného týždňa. Instagram si ich sťahuje z `raw.githubusercontent.com`, preto je repo verejné.

## Zrušiť príspevok

V `queue.json` pridaj k príspevku `"cancelled": true` a ulož (commit). Stačí kedykoľvek pred jeho časom.

## Formát

```json
{"posts": [{
  "id": "2026-12-01-meet-tlak",            // a–z, 0–9, pomlčky; nikdy nemeň po zverejnení
  "at": "2026-12-01T18:00:00+01:00",       // kedy zverejniť
  "type": "carousel",                      // image | carousel (2–10) | reel
  "media": ["2026-w49/01.jpg", "…"],       // cesty v tomto repe alebo https adresy
  "caption": "text s hashtagmi",           // max 2 200 znakov
  "cover": "2026-w50/reel-cover.jpg",      // len reel, nepovinné
  "cancelled": false
}]}
```

Čas `at` je len orientačný: príspevok vyjde náhodne 0–25 min po ňom a ešte o 3–45 s neskôr (nikdy nie v okrúhly čas).
Príspevok starší ako 24 hodín sa už nezverejní (zabudnutá fronta nezaplaví profil). Stav každého príspevku je vo Firestore `igPosts/{id}`.
