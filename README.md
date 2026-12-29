# market-data

Bu dal GitHub Actions tarafından otomatik yazılır; elle düzenlemeyin.

- `daily/<kaynak>/<SEMBOL>.csv`: günlük fiyatlar (her iş günü kapanıştan sonra eklenir)
- `reports/<isim>.json`: haftalık walk-forward araştırma raporları

Bu bir analizdir; buradaki hiçbir şey emir ya da yatırım tavsiyesi değildir.

## Durum
Son çalışma: **Günlük veri toplama**, 2026-12-29 04:02 UTC

### Veri
| Kaynak | Hisse | En güncel gün | En geride kalan |
|---|---|---|---|
| evds | 2 | 2026-12-29 | hepsi güncel |
| yahoo_bist | 44 | 2026-12-28 | VAKBN (2026-12-25) |
| yahoo_us | 31 | 2026-12-28 | SKYT (2026-07-30) |

### Haftalık araştırma
| Rapor | Tür | Tarih | Model | IC t | Toplam (model) | Seçilen strateji → gelecek hafta |
|---|---|---|---|---|---|---|
| bist_likit | sıralama (30/44 elemeden geçti) | 2026-12-26 | FAIL ❌ | 0.21 | -45.6% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_peers | sıralama (15/30 elemeden geçti) | 2026-12-26 | FAIL ❌ | -0.79 | -95.5% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_timeseries | tek hisse | 2026-12-26 | FAIL ❌ | -0.31 | -66.2% | SMTK LONG _(model FAIL: sinyal değil)_ |

#### bist_gorunum: gelecek hafta risk (2026-12-24 kapanışı)
Doğrulama: 466 haftanın %71'inde hareket büyüklüğünü doğru sıraladı (t 12.07); %80'lik aralık gerçekte %77 kapsadı.
| Sıra | Hisse | Beklenen hareket | Olası aralık (%) | Olası aralık (fiyat) |
|---|---|---|---|---|
| 1 | ISCTR | ±5.9% | -7.8% … +10.5% | 11.97 – 14.34 |
| 2 | GUBRF | ±4.9% | -6.5% … +8.7% | 244.16 – 283.63 |
| 3 | PGSUS | ±4.5% | -6.0% … +8.0% | 155.35 – 178.45 |
| 4 | FROTO | ±4.4% | -5.8% … +7.8% | 57.45 – 65.78 |
| 5 | AKSEN | ±4.4% | -5.8% … +7.8% | 57.13 – 65.39 |
| 6 | HALKB | ±4.4% | -5.8% … +7.8% | 36.28 – 41.53 |
| 7 | HEKTS | ±4.2% | -5.6% … +7.6% | 1.39 – 1.58 |
| 8 | EKGYO | ±4.2% | -5.6% … +7.5% | 13.80 – 15.72 |
| 9 | AEFES | ±4.1% | -5.5% … +7.4% | 13.49 – 15.32 |
| 10 | ULKER | ±4.1% | -5.4% … +7.3% | 53.34 – 60.51 |

#### bist_gorunum: 3-6 aylık sıralama
En iyi sonuç: göstergeleri birlikte tartan doğrusal model, 13 hafta tutulduğunda. Grubun ortalamasına göre dönem başına +3.3% (yıllık +14.0%), 35 dönemin %63'inde önde; t=2.24 (eşik 2.64); son 2 yılda da tuttu. Güven: ORTA.

İlk hisseler: PGSUS, THYAO, ISCTR, TOASO, TAVHL (tüm liste `reports/bist_gorunum_siralama.csv`, risk `reports/bist_gorunum_risk.csv`).
