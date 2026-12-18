# Gaming Manuel - Bitirme Projesi

> 🇬🇧 This document is also available in English: [README.md](README.md)

Oyun platformları (Steam, PlayStation, Xbox) üzerinden toplanan verilerin uçtan uca analizi.

## Proje Mimarisi

| Katman | Araç | Amaç |
|--------|------|------|
| Veri Toplama | Fivetran / Zapier | Otomasyon & entegrasyon |
| Temizleme & Analiz | Python (Pandas, SciPy, Scikit-learn) | EDA, hipotez testi, ML |
| Veri Ambarı | BigQuery | Büyük veri sorguları |
| Dönüşüm | dbt | Modelleme & dokümantasyon |
| Versiyon Kontrolü | GitHub | Kod yönetimi & iş birliği |
| Raporlama | Looker Studio & Power BI | Dashboard & görselleştirme |

## Klasör Yapısı

```
Gaming Manuel/
├── data/
│   ├── raw/          # Ham veri (git'e dahil değil)
│   └── processed/    # Temizlenmiş veri
├── notebooks/        # Jupyter notebook'lar (EDA, ML)
├── src/              # Python scriptleri
├── dbt/              # dbt modelleri
├── dashboards/       # Dashboard dışa aktarımları
└── docs/             # Proje dokümantasyonu
```

## Veri Seti

Steam, PlayStation ve Xbox platformlarından toplanan ~60GB oyun verisi:
- Oyuncu aktivitesi ve davranışları
- Oyun popülerliği ve sıralamaları
- Fiyat değişimleri ve trendler
- Tarihsel veriler

## Kurulum

```bash
python -m venv venv
source venv/bin/activate  # Windows: venv\Scripts\activate
pip install -r requirements.txt
```
