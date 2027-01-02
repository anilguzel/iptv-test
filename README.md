# market-data

Bu dal GitHub Actions tarafından otomatik yazılır; elle düzenlemeyin.

- `daily/<kaynak>/<SEMBOL>.csv`: günlük fiyatlar (her iş günü kapanıştan sonra eklenir)
- `reports/<isim>.json`: haftalık walk-forward araştırma raporları

Bu bir analizdir; buradaki hiçbir şey emir ya da yatırım tavsiyesi değildir.

## Durum
Son çalışma: **Haftalık araştırma**, 2027-01-02 13:53 UTC

### Veri
| Kaynak | Hisse | En güncel gün | En geride kalan |
|---|---|---|---|
| evds | 2 | 2026-12-31 | hepsi güncel |
| yahoo_bist | 44 | 2026-12-30 | hepsi güncel |
| yahoo_us | 31 | 2026-12-30 | SKYT (2026-07-30) |

### Haftalık araştırma
| Rapor | Tür | Tarih | Model | IC t | Toplam (model) | Seçilen strateji → gelecek hafta |
|---|---|---|---|---|---|---|
| bist_likit | sıralama (30/44 elemeden geçti) | 2027-01-02 | FAIL ❌ | 0.35 | -29.1% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_peers | sıralama (15/30 elemeden geçti) | 2027-01-02 | FAIL ❌ | -0.85 | -96.2% | **yok** [YOK]: hisse seçme, endeksi tut |
| smtk_timeseries | tek hisse | 2027-01-02 | FAIL ❌ | -0.29 | -67.3% | SMTK LONG _(model FAIL: sinyal değil)_ |

#### bist_gorunum: gelecek hafta risk (2026-12-30 kapanışı)
Doğrulama: 467 haftanın %71'inde hareket büyüklüğünü doğru sıraladı (t 12.09); %80'lik aralık gerçekte %77 kapsadı.
| Sıra | Hisse | Beklenen hareket | Olası aralık (%) | Olası aralık (fiyat) |
|---|---|---|---|---|
| 1 | ULKER | ±5.7% | -7.6% … +10.2% | 59.45 – 70.94 |
| 2 | GUBRF | ±5.4% | -7.2% … +9.7% | 256.43 – 302.92 |
| 3 | EKGYO | ±4.9% | -6.6% … +8.8% | 14.86 – 17.31 |
| 4 | ISCTR | ±4.7% | -6.3% … +8.5% | 12.90 – 14.94 |
| 5 | PGSUS | ±4.7% | -6.2% … +8.4% | 157.71 – 182.31 |
| 6 | HEKTS | ±4.7% | -6.2% … +8.4% | 1.43 – 1.65 |
| 7 | HALKB | ±4.7% | -6.2% … +8.3% | 38.24 – 44.15 |
| 8 | VAKBN | ±4.5% | -5.9% … +8.0% | 25.89 – 29.71 |
| 9 | AKSEN | ±4.4% | -5.8% … +7.9% | 60.26 – 69.03 |
| 10 | TOASO | ±4.3% | -5.7% … +7.7% | 285.23 – 325.74 |

#### bist_gorunum: 3-6 aylık sıralama
En iyi sonuç: göstergeleri birlikte tartan doğrusal model, 13 hafta tutulduğunda. Grubun ortalamasına göre dönem başına +3.3% (yıllık +14.0%), 35 dönemin %63'inde önde; t=2.24 (eşik 2.64); son 2 yılda da tuttu. Güven: ORTA.

İlk hisseler: PGSUS, THYAO, ISCTR, TOASO, TAVHL (tüm liste `reports/bist_gorunum_siralama.csv`, risk `reports/bist_gorunum_risk.csv`).
