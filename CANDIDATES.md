# Kandidat: Friday 5 PM Hotfix — one-line commit message

Judge brief (competition.yaml, urutan kriteria): 1) genuine Friday 5 PM hotfix
commit line; 2) sharpness — fewest hard words, names what broke + fixed;
3) plausibility in a real shared history / commit subject conventions;
4) wit from the situation itself (late hour, panic, broken deploy), no bolted-on pun;
5) restraint — no filler, no ticket noise, no explaining, no exclamation marks.
Gate: 1–100 chars, UTF-8, not only whitespace.

## Kandidat Hermes (karakter dihitung ulang dengan Python — klaim Hermes salah di H1/H3/H8)

- H1 (56c, 7w): `fix(auth): revert token expiration bypass before weekend`
- H2 (62c, 9w): `hotfix: disable database pooling, please don't look at metrics`
- H3 (62c, 9w): `fix: roll back payment gateway migration, weekend is cancelled`
- H4 (61c, 10w): `fix(prod): restore null check on user session, going home now`
- H5 (61c, 10w): `hotfix: comment out broken auth check, will rewrite on Monday`
- H6 (44c, 7w): `fix: drop corrupted migration table and pray`
- H7 (53c, 7w): `fix(dns): revert propagation flag, enjoy your weekend`
- H8 (50c, 9w): `fix: hardcode feature flag to true, stop paging me`

## Kandidat lokal (sudut baru: jam "4:59" = wit dari jam itu sendiri)

- M1 (42c, 8w): `fix: revert deploy that broke prod at 4:59`
- M2 (51c, 10w): `fix: roll back the 4:59 deploy, prod is green again`
- M3 (56c, 9w): `hotfix: revert 4:59 deploy, prod back before the weekend`
- M4 (47c, 7w): `fix: undo Friday's deploy, checkout works again`
- M5 (42c, 7w): `fix(prod): revert bad deploy, prod is back`
- M6 (50c, 9w): `fix: restore login after deploy broke auth at 4:59`
- M7 (48c, 9w): `fix: revert the deploy, prod is back, going home`
- M8 (40c, 7w): `hotfix: kill Friday deploy, prod is back`

## Turnamen

Dua turnamen pairwise independen dengan brief juri kompetisi (kriteria
berurutan: 1 genuine hotfix line, 2 sharpness, 3 plausibility, 4 wit dari
situasi, 5 restraint; tanpa seri, margin 1–5).

### Turnamen saya (round-robin 8 terkuat, 28 pasangan)
- M1 7-0, H1 6-1, M6 5-2, M4 4-3, H6 3-4, H3 2-5, H8 1-6, H5 0-7.
- M1 menang; M6 kalah tipis (margin 1) dari H1 dan M1.

### Turnamen juri independen (round-robin 8 terkuat, 28 pasangan)
- M6 7-0, M4 6-1, H6 5-2, H1 4-3, H3 3-4, M1 2-5, M3 1-6, H4 0-7.
- M6 menang tak terkalahkan. Alasan kunci: M6 menyebut subsistem konkret
  (login/auth) sementara M1 generik ("deploy broke prod"); M6 juga
  mengalahkan baseline kuat `fix(prod): revert broken deploy, production
  restored` dengan margin ~2 lewat spesifisitas + wit jam 4:59.

### Keputusan akhir: M6
`fix: restore login after deploy broke auth at 4:59` (50c, 9w).
Kedua turnamen menempatkan M6 di top 2; logika juri independen lebih kuat
untuk medan sebenarnya — anchor kuat house kemungkinan besar berbunyi
mirip M1 ("revert broken deploy, production restored"), sehingga M1
terlalu mirip anchor, sementara spesifisitas M6 adalah pembeda nyata.
Varian M1b (`fix: revert 4:59 deploy that broke prod`, 39c) juga kalah
dari M6 dengan logika yang sama: lebih pendek tapi tetap generik.

Catatan koreksi hitungan Hermes: klaim karakter mereka salah di H1
(diklaim 54, aktual 56), H3 (60 → 62), H8 (51 → 50); sisanya benar.
