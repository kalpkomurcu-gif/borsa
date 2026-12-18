# Gunluk Tarama — 18.12.2026

Strateji: **erken_dar** | Evren: BIST 100 | Rapor: 2026-12-18 20:00

**Taranan gun (kapanis): 18.12.2026**

Fiyatlar **ham** (duzeltilmemis) kapanistir; aracı kurum ekranindaki fiyatla ayni olmalidir. Gostergeler ise bolunme/bedelsiz duzeltmesi yapilmis seri uzerinde hesaplanir.

## 🟢 ALIM LISTESI — 0 hisse

**18.12.2026 kapanisinda tum kriterler saglandi. Bu hisseler ERTESI ISLEM GUNU ACILISTA alinir.**

Bugun tetiklenen hisse yok — **alim yok.**

Bu normaldir. 5 yillik olcumde erken_dar stratejisi 360 sinyal uretti, yani ortalama ayda ~6. Sinyalsiz gunler cogunluktadir; sinyal uretmek icin kriter gevsetmek sistemi bozar.

## 🟡 Izleme listesi (11) — bilgi amacli

Kurulum tamam (dar baz + zirveye yakin), tetik gelmedi. **Buradan alim YAPILMAZ** — alim listesi yukaridaki.

Bu liste sadece "hangi hisseler kurulmus durumda" sorusunu cevaplar. Alim seviyesine yakin olmak sinyal degildir: hacim ve tepede kapanis o gun ayrica gerceklesmeli ve bu ancak kapanista belli olur.

| Hisse | Bugunku fiyat | **ALIM SEVIYESI** | Uzaklik | Stop (bu seviyeden) | Eksik kriter | Baz gen. |
|---|---|---|---|---|---|---|
| **THYAO** | 337.75 | **340.25** | 0.7% | 321.20 | kirilim, rvol2 | 12.1% |
| **ASELS** | 354.25 | **360.75** | 1.8% | 334.63 | kirilim, rvol2 | 16.1% |
| **TUPRS** | 347.50 | **356.00** | 2.4% | 330.65 | kirilim, rvol2 | 13.6% |
| **MPARK** | 447.75 | **458.75** | 2.5% | 429.98 | kirilim, rvol2 | 11.7% |
| **ALARK** | 107.20 | **111.50** | 4.0% | 104.07 | kirilim, rvol2 | 13.0% |
| **BIMAS** | 390.50 | **397.00** | 1.7% | 375.38 | kirilim, rvol2, tepede_kapanis | 11.0% |
| **BRSAN** | 694.50 | **706.50** | 1.7% | 656.46 | kirilim, rvol2, tepede_kapanis | 17.5% |
| **CCOLA** | 80.30 | **83.75** | 4.3% | 78.43 | kirilim, rvol2, tepede_kapanis | 14.3% |
| **GARAN** | 139.80 | **148.40** | 6.2% | 140.23 | kirilim, rvol2, tepede_kapanis | 11.0% |
| **KCHOL** | 181.10 | **194.60** | 7.5% | 184.44 | kirilim, rvol2, tepede_kapanis | 9.4% |
| **ENJSA** | 104.80 | **113.60** | 8.4% | 106.56 | kirilim, rvol2, tepede_kapanis | 13.6% |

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
