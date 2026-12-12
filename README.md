# market-data

Bu dal GitHub Actions tarafından otomatik yazılır; elle düzenlemeyin.

- `daily/<kaynak>/<SEMBOL>.csv`: günlük fiyatlar (her iş günü kapanıştan sonra eklenir)
- `reports/<isim>.json`: haftalık walk-forward araştırma raporları

Bu bir analizdir; buradaki hiçbir şey emir ya da yatırım tavsiyesi değildir.

## Durum
Son çalışma: **Günlük veri toplama**, 2026-12-12 11:31 UTC

### Veri
| Kaynak | Hisse | En güncel gün | En geride kalan |
|---|---|---|---|
| evds | 2 | 2026-12-11 | hepsi güncel |
| yahoo_bist | 44 | 2026-12-11 | hepsi güncel |
| yahoo_us | 31 | 2026-12-11 | SKYT (2026-07-30) |

### Haftalık araştırma
| Rapor | Tür | Tarih | Model | IC t | Toplam (model) | Seçilen strateji → gelecek hafta |
|---|---|---|---|---|---|---|
| bist_likit | sıralama (30/44 elemeden geçti) | 2026-12-05 | FAIL ❌ | 0.20 | -37.5% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_peers | sıralama (15/30 elemeden geçti) | 2026-12-05 | FAIL ❌ | -0.80 | -95.3% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_timeseries | tek hisse | 2026-12-05 | FAIL ❌ | -1.05 | -66.4% | SMTK FLAT _(model FAIL: sinyal değil)_ |

#### bist_gorunum: gelecek hafta risk (2026-12-04 kapanışı)
Doğrulama: 463 haftanın %71'inde hareket büyüklüğünü doğru sıraladı (t 11.99); %80'lik aralık gerçekte %77 kapsadı.
| Sıra | Hisse | Beklenen hareket | Olası aralık (%) | Olası aralık (fiyat) |
|---|---|---|---|---|
| 1 | HEKTS | ±5.8% | -7.7% … +10.4% | 1.33 – 1.59 |
| 2 | AKSEN | ±5.8% | -7.6% … +10.3% | 57.13 – 68.21 |
| 3 | EREGL | ±5.0% | -6.7% … +9.0% | 28.10 – 32.80 |
| 4 | GUBRF | ±4.9% | -6.6% … +8.8% | 263.96 – 307.46 |
| 5 | EKGYO | ±4.8% | -6.4% … +8.6% | 14.29 – 16.58 |
| 6 | TOASO | ±4.6% | -6.1% … +8.3% | 232.47 – 268.20 |
| 7 | ULKER | ±4.6% | -6.1% … +8.2% | 58.03 – 66.88 |
| 8 | PETKM | ±4.6% | -6.0% … +8.1% | 13.77 – 15.85 |
| 9 | TAVHL | ±4.5% | -5.9% … +8.0% | 274.25 – 314.72 |
| 10 | PGSUS | ±4.4% | -5.9% … +7.9% | 142.57 – 163.53 |

#### bist_gorunum: 3-6 aylık sıralama
En iyi sonuç: göstergeleri birlikte tartan doğrusal model, 13 hafta tutulduğunda. Grubun ortalamasına göre dönem başına +3.3% (yıllık +14.0%), 35 dönemin %63'inde önde; t=2.24 (eşik 2.64); son 2 yılda da tuttu. Güven: ORTA.

İlk hisseler: THYAO, AKSEN, PGSUS, TAVHL, TOASO (tüm liste `reports/bist_gorunum_siralama.csv`, risk `reports/bist_gorunum_risk.csv`).
