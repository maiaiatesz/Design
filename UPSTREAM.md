# Származás és frissítés

Ez a repó a **[nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)**
projekt teljes tartalmának másolata, nem fork: nincs git-kapcsolata az eredetivel.

| | |
|---|---|
| Eredeti | `github.com/nextlevelbuilder/ui-ux-pro-max-skill` |
| Átvett commit | `a45cc5703bdfaa7899fa09143892b563eb1c7ccc` |
| A commit dátuma | 2026-12-01 17:11:00 +0700 |
| Átvétel dátuma | 2026-12-01 |
| Verzió | 2.15.0 (`skill.json`, `plugin.json`) |
| Licenc | MIT, Copyright (c) 2024 Next Level Builder — a `LICENSE` fájl változatlanul megőrizve |

Az eredeti projektet aktívan fejlesztik (az átvett commit az átvétel napján született), tehát ez a
másolat a fenti commit állapotát tükrözi, és onnantól külön utat jár.

## Mit változtattunk az átvételkor

Egyetlen dolgot: a `.github/workflows/` könyvtár **`.github/workflows-upstream/`** néven szerepel.
A GitHub csak a `workflows/` könyvtárból futtat, így a fájlok megmaradtak referenciaként, de nem
indulnak el. Ennek az az oka, hogy az eredeti hat munkafolyamata ebben a repóban zajt vagy kárt
okozna:

- `release.yml` — minden `push` után semantic release-t futtat; itt tag-eket és kiadásokat
  gyártana egy olyan verziószámozásra, amelyet nem mi kezelünk
- `bump-versions.yml` — kiadás után verziószámot emel és pull requestet nyit
- `refresh-catalogs.yml` — ütemezetten fut, és `GOOGLE_FONTS_API_KEY` titkot vár, ami itt nincs
- `tests.yml`, `smoke-stacks.yml`, `check-asset-sync.yml` — `push` és `pull_request` eseményre
  futnak; a fejlesztői láncra vannak szabva, nem erre a használatra

Ha valamelyikre mégis szükség van, elég visszamozgatni a `workflows/` könyvtárba — de előbb érdemes
átnézni, mit tesz, és milyen titkot vár.

## Telepítés innen

Ez a repó tartalmazza a `.claude-plugin/marketplace.json`-t, tehát saját marketplace-ként
hozzáadható, és a hét skill (`ui-ux-pro-max`, `ui-styling`, `design`, `design-system`, `brand`,
`slides`, `banner-design`) innen telepíthető:

- a Customize menü Plugins fülén az „Add" → „Add marketplace" lehetőséggel, a repó URL-jével
- terminálból: `claude plugin marketplace add maiaiatesz/design`

Mivel a repó privát, a hozzáadás a saját fiókkal működik.

## Frissítés az eredetiből

A másolat nem követi automatikusan az eredetit. Ha később szintre kell hozni, két út van.

**Egyszeri összefűzés git-tel** (megtartja a helyi változtatásokat, de kézi feloldást kérhet):

```bash
git remote add upstream https://github.com/nextlevelbuilder/ui-ux-pro-max-skill.git
git fetch upstream
git merge upstream/main --allow-unrelated-histories
# a workflows átnevezést és ezt a fájlt az összefűzés után ellenőrizd
```

Az `--allow-unrelated-histories` azért kell, mert ez a repó nem az eredeti history-jából indult.

**Tartalomcsere** (egyszerűbb, ha a helyi változtatás csak a fenti kettő):

```bash
git fetch upstream
git checkout upstream/main -- .
mv .github/workflows .github/workflows-upstream
git checkout HEAD -- UPSTREAM.md
git commit -am "Frissítés az eredetiből: <commit hash>"
```

Mindkét esetben érdemes ezt a fájlt átírni az új commit hashére és dátumára, különben a következő
frissítésnél nem lesz tudható, honnan indultunk.

## Mi van a repóban

A gyökérben az eredeti dokumentáció (tíz nyelven), a `cli/` az npm-csomag forrása, a `src/` a
skillek forrásanyaga, a `stack/` a technológiai útmutatók, a `gallery/`, `preview/`, `screenshots/`
és `projects/` a bemutatóanyagok. A működéshez a telepítés szempontjából a `.claude-plugin/` és a
`.claude/skills/` elég; a hét skill önálló, csak a saját `references/`, `scripts/` és `data/`
mappájára hivatkozik.

A `.claude/skills/ui-styling/canvas-fonts/` 81 fájlja TrueType betűkészlet, mindegyik mellett az
SIL Open Font License szövegével — a továbbadásuk ezért rendben van.
