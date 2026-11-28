# S&P 500 Sektör ETF'leri — Makroekonomik Olay Çalışması (Event Study)

Büyük makroekonomik şoklarda (seçim, pandemi, savaş) S&P 500 sektörlerinin piyasadan nasıl ayrıştığını
**olay çalışması** yöntemiyle, **anormal getiri (AR)** ve **kümülatif anormal getiri (CAR)** üzerinden inceleyen ve
buradan **defansif portföy stratejileri** çıkaran bir finansal veri bilimi projesi.

**Teknolojiler:** Python, Pandas, Matplotlib, SciPy, yfinance

---

## Araştırma Sorusu

> Makroekonomik şoklarda hangi sektörler piyasadan (SPY) olumlu ya da olumsuz ayrışıyor?

## Veri

`Veri_Hatti.ipynb` ile yfinance'ten indirilen günlük veriler (`sp500_olay_calismasi_ham_veri.csv`, 17.520 satır).

| # | Olay günü (T=0) | Olay |
|---|---|---|
| 1 | 08.11.2016 | ABD Başkanlık Seçimleri |
| 2 | 11.03.2020 | COVID-19 Pandemisi |
| 3 | 24.02.2022 | Rusya – Ukrayna Savaşı |
| 4 | 15.04.2024 | İsrail – İran Gerilimi |
| 5 | 05.11.2024 | ABD Başkanlık Seçimleri |

**Varlıklar:** SPY (piyasa), sektör ETF'leri `XLK, XLF, XLE, XLV, ITA, XLP, XLY, XLRE`, altın `GLD` ve ham petrol `CL=F`.

## Yöntem

1. **Anormal getiri:** AR = varlığın log getirisi − aynı gün SPY'ın log getirisi
2. **CAR:** olay penceresindeki AR'ların toplamı. Olay günü sayacı (`T0_Goreceli_Gun`) takvim günü olduğundan hafta sonları AR = 0 kabul edilir.
3. **Pencereler:** [−3, +3] kısa vadeli tepki (t-testi bu pencerede), [−10, +10] daha geniş tepki
4. **t-testi:** her sektör için 5 olayın CAR değerleriyle "ortalama CAR = 0" hipotezi
5. **Volatilite:** olay öncesi ve sonrası ortalama 10 günlük volatilite (COVID dahil ve hariç)

## Bulgular

| Varlık | CAR [−3, +3] | CAR [−10, +10] | Yorum |
|---|---|---|---|
| Ham petrol (CL=F) | −%4,3 | −%7,8 | İki pencerede de negatif; 5 olayın 4'ünde negatif |
| Enerji (XLE) | −%3,5 | −%3,4 | İki pencerede de negatif; en büyük kayıp COVID'de (−%17,8) |
| Sağlık (XLV) | +%1,2 | +%1,6 | İki pencerede de pozitif; 5 olayın 4'ünde pozitif |
| Finans (XLF) | +%1,6 | +%0,2 | Kısa pencerede pozitif, geniş pencerede sıfıra yakın |
| Altın (GLD) | −%2,6 | +%2,9 | Pencereye göre işaret değiştiriyor |

![Sektör bazlı CAR](images/03_sektor_car.png)

- **İstatistik:** Hiçbir sektörde p < 0,05 değil (en düşük: CL=F, p = 0,24). Yalnızca 5 olay olduğu için testin gücü düşük; sonuçlar yön gösterir, kesin kanıt değildir.
- **Volatilite:** Olaydan sonra artıyor. Olay öncesine göre T+10'da **1,85 kat**, COVID hariç **1,35 kat**. Artışın büyük kısmı COVID'den geliyor ama diğer olaylarda da görülüyor.

![CAR olay penceresi](images/01_car_olay_penceresi.png)
![Volatilite](images/02_volatilite.png)

## Defansif Strateji Çıkarımları

1. **Enerji ve petrol riskini azaltmak veya hedge etmek:** iki pencerede de en çok negatif ayrışan varlıklar.
2. **Sağlık (XLV) en tutarlı defansif aday:** iki pencerede de ve çoğu olayda pozitif.
3. **Altını tek başına hedge olarak görmemek:** etkisi pencereye göre değişiyor.
4. **Pozisyon büyüklüğünü volatiliteye göre ayarlamak:** olay sonrasında volatilite belirgin biçimde artıyor.

**Kısıt:** Sonuçlarda COVID baskın ve örneklem yalnızca 5 olay; bu çıkarımlar kesin kural değil, yön gösterici.

## Proje Yapısı

```
Veri-Bilimi-Projesi/
├── sp500_olay_calismasi_eda_G.ipynb   # Analiz: AR, CAR, volatilite, t-testi, sonuçlar
├── Veri_Hatti.ipynb                   # Verinin yfinance'ten indirilip hazırlanması
├── sp500_olay_calismasi_ham_veri.csv  # Analizde kullanılan veri
├── images/                            # Notebook'un ürettiği grafikler
├── requirements.txt
└── README.md
```

## Kurulum

```bash
pip install -r requirements.txt
jupyter notebook sp500_olay_calismasi_eda_G.ipynb
```

Veri repoda bulunduğundan analiz notebook'u doğrudan çalışır. Veriyi yeniden indirmek için `Veri_Hatti.ipynb` kullanılabilir (internet bağlantısı gerekir).

## İlgili Çalışma

- Yürük, M. F. (2022). Rusya-Ukrayna savaşının Borsa İstanbul BİST 100 endeksine etkisinin olay çalışması ile analizi. *Turkish Studies – Economy*, 17(3), 869–881. https://dx.doi.org/10.7827/TurkishStudies.62043
