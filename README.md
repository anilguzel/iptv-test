# market-data

Bu dal GitHub Actions tarafından otomatik yazılır; elle düzenlemeyin.

- `daily/<kaynak>/<SEMBOL>.csv`: günlük fiyatlar (her iş günü kapanıştan sonra eklenir)
- `reports/<isim>.json`: haftalık walk-forward araştırma raporları

Bu bir analizdir; buradaki hiçbir şey emir ya da yatırım tavsiyesi değildir.

## Durum
Son çalışma: **Günlük veri toplama**, 2026-12-19 00:54 UTC

### Veri
| Kaynak | Hisse | En güncel gün | En geride kalan |
|---|---|---|---|
| evds | 2 | 2026-12-18 | hepsi güncel |
| yahoo_bist | 44 | 2026-12-17 | hepsi güncel |
| yahoo_us | 31 | 2026-12-18 | SKYT (2026-07-30) |

### Haftalık araştırma
| Rapor | Tür | Tarih | Model | IC t | Toplam (model) | Seçilen strateji → gelecek hafta |
|---|---|---|---|---|---|---|
| bist_likit | sıralama (30/44 elemeden geçti) | 2026-12-12 | FAIL ❌ | 0.08 | -42.3% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_peers | sıralama (15/30 elemeden geçti) | 2026-12-12 | FAIL ❌ | -0.62 | -96.3% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_timeseries | tek hisse | 2026-12-12 | FAIL ❌ | -0.75 | -66.4% | SMTK FLAT _(model FAIL: sinyal değil)_ |

#### bist_gorunum: gelecek hafta risk (2026-12-11 kapanışı)
Doğrulama: 464 haftanın %71'inde hareket büyüklüğünü doğru sıraladı (t 12.04); %80'lik aralık gerçekte %77 kapsadı.
| Sıra | Hisse | Beklenen hareket | Olası aralık (%) | Olası aralık (fiyat) |
|---|---|---|---|---|
| 1 | TOASO | ±5.5% | -7.3% … +9.9% | 252.31 – 299.07 |
| 2 | PGSUS | ±5.2% | -7.0% … +9.4% | 147.84 – 173.78 |
| 3 | GUBRF | ±4.9% | -6.5% … +8.7% | 259.50 – 301.71 |
| 4 | THYAO | ±4.8% | -6.4% … +8.6% | 312.76 – 362.56 |
| 5 | FROTO | ±4.7% | -6.2% … +8.4% | 56.87 – 65.73 |
| 6 | HEKTS | ±4.5% | -6.0% … +8.0% | 1.34 – 1.53 |
| 7 | AKSEN | ±4.4% | -5.9% … +7.9% | 59.38 – 68.11 |
| 8 | TTKOM | ±4.3% | -5.7% … +7.7% | 38.53 – 43.99 |
| 9 | ULKER | ±4.3% | -5.7% … +7.6% | 54.94 – 62.70 |
| 10 | TUPRS | ±4.2% | -5.5% … +7.5% | 299.89 – 341.19 |

#### bist_gorunum: 3-6 aylık sıralama
En iyi sonuç: göstergeleri birlikte tartan doğrusal model, 13 hafta tutulduğunda. Grubun ortalamasına göre dönem başına +3.3% (yıllık +14.0%), 35 dönemin %63'inde önde; t=2.24 (eşik 2.64); son 2 yılda da tuttu. Güven: ORTA.

İlk hisseler: PGSUS, THYAO, TOASO, AKSEN, TAVHL (tüm liste `reports/bist_gorunum_siralama.csv`, risk `reports/bist_gorunum_risk.csv`).
