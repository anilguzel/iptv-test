# market-data

Bu dal GitHub Actions tarafından otomatik yazılır; elle düzenlemeyin.

- `daily/<kaynak>/<SEMBOL>.csv`: günlük fiyatlar (her iş günü kapanıştan sonra eklenir)
- `reports/<isim>.json`: haftalık walk-forward araştırma raporları

Bu bir analizdir; buradaki hiçbir şey emir ya da yatırım tavsiyesi değildir.

## Durum
Son çalışma: **Günlük veri toplama**, 2026-12-22 02:53 UTC

### Veri
| Kaynak | Hisse | En güncel gün | En geride kalan |
|---|---|---|---|
| evds | 2 | 2026-12-22 | hepsi güncel |
| yahoo_bist | 44 | 2026-12-21 | VAKBN (2026-12-18) |
| yahoo_us | 31 | 2026-12-21 | SKYT (2026-07-30) |

### Haftalık araştırma
| Rapor | Tür | Tarih | Model | IC t | Toplam (model) | Seçilen strateji → gelecek hafta |
|---|---|---|---|---|---|---|
| bist_likit | sıralama (30/44 elemeden geçti) | 2026-12-19 | FAIL ❌ | 0.09 | -40.3% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_peers | sıralama (15/30 elemeden geçti) | 2026-12-19 | FAIL ❌ | -0.86 | -96.1% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_timeseries | tek hisse | 2026-12-19 | FAIL ❌ | -0.51 | -66.2% | SMTK FLAT _(model FAIL: sinyal değil)_ |

#### bist_gorunum: gelecek hafta risk (2026-12-17 kapanışı)
Doğrulama: 465 haftanın %71'inde hareket büyüklüğünü doğru sıraladı (t 12.09); %80'lik aralık gerçekte %77 kapsadı.
| Sıra | Hisse | Beklenen hareket | Olası aralık (%) | Olası aralık (fiyat) |
|---|---|---|---|---|
| 1 | GUBRF | ±5.3% | -7.1% … +9.5% | 246.08 – 289.84 |
| 2 | TOASO | ±4.8% | -6.4% … +8.6% | 268.95 – 311.85 |
| 3 | VAKBN | ±4.8% | -6.3% … +8.5% | 24.92 – 28.86 |
| 4 | PGSUS | ±4.6% | -6.1% … +8.3% | 155.43 – 179.27 |
| 5 | AKSEN | ±4.5% | -6.0% … +8.0% | 60.69 – 69.74 |
| 6 | HEKTS | ±4.3% | -5.8% … +7.7% | 1.34 – 1.53 |
| 7 | THYAO | ±4.2% | -5.6% … +7.5% | 312.58 – 355.76 |
| 8 | ULKER | ±4.0% | -5.3% … +7.1% | 55.35 – 62.62 |
| 9 | HALKB | ±4.0% | -5.3% … +7.1% | 33.26 – 37.62 |
| 10 | EKGYO | ±3.9% | -5.2% … +7.0% | 14.07 – 15.88 |

#### bist_gorunum: 3-6 aylık sıralama
En iyi sonuç: göstergeleri birlikte tartan doğrusal model, 13 hafta tutulduğunda. Grubun ortalamasına göre dönem başına +3.3% (yıllık +14.0%), 35 dönemin %63'inde önde; t=2.24 (eşik 2.64); son 2 yılda da tuttu. Güven: ORTA.

İlk hisseler: PGSUS, THYAO, TOASO, TAVHL, AKSEN (tüm liste `reports/bist_gorunum_siralama.csv`, risk `reports/bist_gorunum_risk.csv`).
