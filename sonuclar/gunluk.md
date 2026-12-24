# Gunluk Tarama — 24.12.2026

Strateji: **erken_dar** | Evren: BIST 100 | Rapor: 2026-12-24 20:50

**Taranan gun (kapanis): 24.12.2026**

Fiyatlar **ham** (duzeltilmemis) kapanistir; aracı kurum ekranindaki fiyatla ayni olmalidir. Gostergeler ise bolunme/bedelsiz duzeltmesi yapilmis seri uzerinde hesaplanir.

## 🟢 ALIM LISTESI — 0 hisse

**24.12.2026 kapanisinda tum kriterler saglandi. Bu hisseler ERTESI ISLEM GUNU ACILISTA alinir.**

Bugun tetiklenen hisse yok — **alim yok.**

Bu normaldir. 5 yillik olcumde erken_dar stratejisi 360 sinyal uretti, yani ortalama ayda ~6. Sinyalsiz gunler cogunluktadir; sinyal uretmek icin kriter gevsetmek sistemi bozar.

## 🟡 Izleme listesi (11) — bilgi amacli

Kurulum tamam (dar baz + zirveye yakin), tetik gelmedi. **Buradan alim YAPILMAZ** — alim listesi yukaridaki.

Bu liste sadece "hangi hisseler kurulmus durumda" sorusunu cevaplar. Alim seviyesine yakin olmak sinyal degildir: hacim ve tepede kapanis o gun ayrica gerceklesmeli ve bu ancak kapanista belli olur.

| Hisse | Bugunku fiyat | **ALIM SEVIYESI** | Uzaklik | Stop (bu seviyeden) | Eksik kriter | Baz gen. |
|---|---|---|---|---|---|---|
| **ASELS** | 365.25 | **365.75** | 0.1% | 341.52 | kirilim, rvol2 | 16.1% |
| **BIMAS** | 394.75 | **399.75** | 1.3% | 379.49 | kirilim, rvol2 | 12.3% |
| **MPARK** | 438.50 | **458.75** | 4.6% | 431.33 | kirilim, tepede_kapanis | 11.7% |
| **THYAO** | 340.25 | **343.75** | 1.0% | 325.15 | kirilim, rvol2, tepede_kapanis | 13.3% |
| **TUPRS** | 348.25 | **356.00** | 2.2% | 332.68 | kirilim, rvol2, tepede_kapanis | 12.7% |
| **GARAN** | 140.70 | **144.00** | 2.3% | 136.34 | kirilim, rvol2, tepede_kapanis | 7.7% |
| **BRSAN** | 670.00 | **706.50** | 5.4% | 659.75 | kirilim, rvol2, tepede_kapanis | 12.7% |
| **ENJSA** | 105.00 | **110.90** | 5.6% | 104.34 | kirilim, rvol2, tepede_kapanis | 10.9% |
| **ALARK** | 104.90 | **111.50** | 6.3% | 104.54 | kirilim, rvol2, tepede_kapanis | 11.6% |
| **KCHOL** | 180.80 | **194.60** | 7.6% | 185.16 | kirilim, rvol2, tepede_kapanis | 9.4% |
| **CCOLA** | 76.40 | **83.75** | 9.6% | 78.55 | kirilim, rvol2, tepede_kapanis | 12.9% |

## Nasil kullanilir

1. Tarama her islem gunu **kapanistan sonra** calisir.
2. **ALIM LISTESI**'ndeki hisseleri ertesi islem gunu **acilista** al. Baska sart aramana gerek yok — kriterlerin hepsi sinyal gununun kapanisinda zaten dogrulandi.
3. Gerceklesen alis fiyatina gore stopu kur (tablodaki yuzde kadar asagi). Hisse yukseldikce stopu yukari cek, asla asagi indirme.
4. Alim listesi bossa o gun islem yok. Zorlamak yok.

Bu akis kasten basit: gun ici takip, seviye bekleme, emir kurma yok. Bedeli olculdu — kapanista almaya gore islem basina 0.80 puan. Karsiliginda her gun ekran basinda olmak zorunda kalmiyorsun.

## Kriterler

- `kurulum` **dar_baz** — Son 20 gunluk baz genisligi < %18 — dar baz kaliteli kirilim verir
- `kurulum` **zirveye_yakin** — Fiyat 52 hafta zirvesinin %80'i uzerinde
- `tetik` **kirilim** — Kapanis > onceki 20 gunun en yuksegi — tanimi geregi hareketin 1. gunu
- `tetik` **rvol2** — Hacim, onceki 20 gun medyaninin 2 katindan fazla
- `tetik` **tepede_kapanis** — Kapanis gunun araliginin ust %30'unda — gun boyu alici baskisi

## Sutunlar

- **RVOL** — bugunku hacim / onceki 20 gunun medyani. 2x uzeri = patlama.
- **Baz gen.** — son 20 gunun dip-tepe genisligi. Dar baz (<%18) daha temiz kirilim verir.
- **52h zirve** — fiyatin 52 haftalik zirveye orani.
- **Kapanis konum** — kapanisin gun ici araliktaki yeri. %70 uzeri = gun boyu alici baskisi.
- **Kirilim seviyesi** — onceki 20 gunun en yuksegi. Kapanis bunu gecerse tetik olusur.
- **Uzaklik** — kirilim seviyesine kalan mesafe. **Negatif ise fiyat seviyeyi ZATEN gecmis**, sinyal baska bir kriterle bekliyor (genelde hacim). Eksik kriter sutunu hangisi oldugunu soyler.
- **Onerilen stop** — giris - 2 x ATR(20). Sabit yuzde degil, hissenin kendi oynakligina gore.

---
Fiyatlar kapanistir; gercek islem fiyati ertesi gun acilisina gore degisir. Bu bir yatirim tavsiyesi degildir.
