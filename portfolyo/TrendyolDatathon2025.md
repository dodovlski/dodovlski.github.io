# 🛍️ Trendyol E-Ticaret Datathon & Hackathon 2025


## 📋 Proje Özeti

**Trendyol E-Ticaret Hackathonu 2025**, Türkiye'nin en büyük e-ticaret platformu Trendyol tarafından düzenlenen, moda kategorisinde arama sonuçlarının optimizasyonunu hedefleyen bir veri bilimi yarışmasıdır. Proje iki ana aşamadan oluşmaktadır:

| Aşama | Açıklama | Platform |
|-------|----------|----------|
| **1. Aşama (Datathon)** | Kaggle üzerinde sıralama modeli geliştirme | Kaggle |
| **2. Aşama (Hackathon)** | Canlı demo ile anlamsal ürün öneri sistemi | Teknofest |

---

## 🎯 Problem Tanımı

### Amaç
Belirli bir kullanıcı, arama terimi ve tarih kombinasyonu (oturum) için:
- **Tıklama (Clicked)** tahminlemesi
- **Sipariş (Ordered)** tahminlemesi

yaparak, bu aksiyonların gerçekleşme olasılığına göre ürünleri sıralamak.

### Değerlendirme Metriki
```
Final Skor = 0.3 × AUC_click + 0.7 × AUC_order
```

> **Not:** Sipariş tahminlerinin doğruluğu, tıklama tahminlerine göre daha yüksek ağırlığa sahiptir.

---

## 🗂️ Proje Yapısı

```
Trendyol-Hackhaton-25-main/
├── Trendyol Datathon/
│   ├── GROK_697.py              # Ana ML modeli (~1400 satır)
│   ├── FingerSnap_Last.ipynb    # Jupyter notebook çözümü
│   ├── Grok_697.csv             # Çıktı dosyası (~51MB)
│   └── FingerSnap_Yonerge.pdf   # Yarışma yönergesi
│
├── Trendyol Hack/
│   ├── trendyol_hackathon.py    # Hackathon çözümü
│   ├── example_app.py           # Streamlit demo uygulaması
│   ├── overview.markdown        # Veri seti dokümantasyonu
│   ├── Rehber.md                # 2. aşama rehberi
│   └── trendyol_hackathon.ipynb # Colab notebook
│
└── .gitattributes
```

---

## 🔧 Kullanılan Teknolojiler

### Veri İşleme & Analiz
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **Polars** | Yüksek performanslı DataFrame işlemleri |
| **Pandas** | Veri manipülasyonu |
| **NumPy** | Sayısal hesaplamalar |

### Makine Öğrenmesi
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **CatBoost (Ranker)** | Learning-to-Rank modeli |
| **Scikit-learn** | Feature engineering, cross-validation |
| **TruncatedSVD** | Boyut indirgeme |

### Doğal Dil İşleme & Embedding
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **Sentence Transformers** | Metin embedding oluşturma |
| **TY-ecomm-embed** | Trendyol'un özel e-ticaret embedding modeli |
| **TF-IDF Vectorizer** | Terim frekansı özellik çıkarımı |

### Vektör Arama
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **FAISS** | Yüksek hızlı benzerlik araması |
| **IndexFlatIP** | Kosinüs benzerliği hesaplama |

### Web Uygulaması
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **Streamlit** | İnteraktif web arayüzü |
| **Ngrok** | Uygulama sunumu (tunneling) |

---

## 📊 Veri Seti Analizi

### Veri Boyutu
- **5.4+ Milyon** ürün metadata kaydı
- **2.7 Milyon** eğitim oturumu
- **3 Milyon** test oturumu
- **32 Milyon+** arama log kaydı

### Ana Veri Setleri

| Dosya | Satır Sayısı | Açıklama |
|-------|-------------|----------|
| `metadata.parquet` | 5,414,049 | Ürün kategori ve özellik bilgileri |
| `train_sessions.parquet` | 2,773,805 | Eğitim verileri (tıklama/sipariş etiketli) |
| `test_sessions.parquet` | 2,988,697 | Test verileri |
| `content_sitewide_log.parquet` | 23,977,263 | Site geneli ürün etkileşimleri |
| `content_search_log.parquet` | 32,128,237 | Arama davranış logları |

### Özellik Kategorileri
- **Kategori:** level1, level2, leaf category (1145 benzersiz kategori)
- **Ürün Özellikleri:** attribute_type_count, merchant_count
- **AI Etiketleri:** cv_tags (görsel analiz ile üretilmiş)
- **Zaman Bilgisi:** content_creation_date

---

## 🧠 Model Mimarisi

### 1. Aşama: CatBoost Ranking Modeli

```python
# Model Konfigürasyonu
CATBOOST_PARAMS = {
    'clicked': {
        'loss_function': 'YetiRankPairwise',
        'depth': 7,
        'learning_rate': 0.045,
        'iterations': 1500
    },
    'ordered': {
        'loss_function': 'YetiRank',
        'depth': 9,
        'learning_rate': 0.035,
        'iterations': 2000
    }
}
```

### 2. Aşama: Anlamsal Arama + Sıralama Pipeline'ı

```
┌─────────────────┐    ┌──────────────────┐    ┌────────────────┐
│  Kullanıcı      │───▶│  Embedding       │───▶│  FAISS         │
│  Sorgusu        │    │  (Transformer)   │    │  Index Arama   │
└─────────────────┘    └──────────────────┘    └────────────────┘
                                                       │
                                                       ▼
┌─────────────────┐    ┌──────────────────┐    ┌────────────────┐
│  Sonuç          │◀───│  Weighted        │◀───│  CatBoost      │
│  Sıralama       │    │  Scoring         │    │  Reranking     │
└─────────────────┘    └──────────────────┘    └────────────────┘
```

---

## 🔬 Özellik Mühendisliği (Feature Engineering)

### Kullanıcı Özellikleri
```python
# Demografik
- user_age, user_age_decade
- user_tenure_in_days, user_tenure_category

# Davranışsal
- user_total_clicks, user_total_orders
- user_conversion_rate, user_cart_rate
- user_clicks_decayed (zaman ağırlıklı)

# Tercihler
- user_top_level1_cat, user_top_level2_cat
- user_avg_price, user_price_std
```

### Ürün Özellikleri
```python
# Temel
- selling_price, discount_rate, has_discount
- rating, log_review_count

# Popülerlik
- content_total_clicks, content_total_orders
- content_conversion_rate
- is_trending, content_recent_ratio

# Arama Performansı
- content_search_ctr
- content_term_diversity
```

### Etkileşim Özellikleri
```python
# Kullanıcı-Ürün Geçmişi
- uc_hist_clicks, uc_hist_orders
- uc_personal_conversion
- uc_days_since_interaction

# Bağlam
- session_size, position_in_session
- is_user_preferred_category
- price_diff (kullanıcı ortalamasına göre)
```

---

## 📈 Sonuçlar & Performans

### Model Performansı
| Metrik | Clicked | Ordered |
|--------|---------|---------|
| **CV AUC** | ~0.78 | ~0.82 |
| **Validation** | 0.75-0.80 | 0.78-0.85 |

### Beklenen Final Skor
```
Beklenen Skor = 0.3 × 0.78 + 0.7 × 0.82 ≈ 0.808
```

---

## 🖥️ Demo Uygulaması

### Streamlit Arayüzü Özellikleri
- **Anlamsal Arama:** Doğal dil sorguları ile ürün arama
- **Gerçek Zamanlı Sıralama:** FAISS + CatBoost kombinasyonu
- **Dinamik Veri Yenileme:** Frontend verisini yenileme butonu
- **Responsive Tasarım:** Modern kart tabanlı ürün gösterimi

### Çalıştırma
```bash
# Yerel sunucu
streamlit run app.py --server.port 8501

# Dış erişim için Ngrok
ngrok http 127.0.0.1:8501 --basic-auth="user:pass"
```

---

## 💡 Öğrenilen Dersler

### Teknik Zorluklar
1. **Büyük Veri İşleme:** 5M+ ürün için embedding oluşturma (~1.5 saat)
2. **Null Değer Yönetimi:** Stratejik imputation teknikleri
3. **Zaman Serileri:** Temporal validation splits

### Çözüm Yaklaşımları
- **Polars** ile bellek optimizasyonu (Pandas yerine)
- **Batch Processing** ile GPU bellek yönetimi
- **Time-Decay** fonksiyonları ile güncellik ağırlıklandırma

---

## 🏆 Proje Çıktıları

| Çıktı | Açıklama |
|-------|----------|
| `product_embeddings.parquet` | 5.4M ürün embedding vektörleri |
| `faiss_index.bin` | Optimize edilmiş vektör indeksi |
| `catboost_clicked_model.cbm` | Tıklama tahmin modeli |
| `catboost_ordered_model.cbm` | Sipariş tahmin modeli |
| `content_features.parquet` | Mühendislik yapılmış özellikler |

---

## 🔗 Bağlantılar

- **Kaggle Yarışması:** [Trendyol E-Ticaret Hackathonu 2025](https://www.kaggle.com/competitions/trendyol-e-ticaret-hackathonu-2025-kaggle)
- **Embedding Modeli:** [Trendyol/TY-ecomm-embed-multilingual-base-v1.2.0](https://huggingface.co/Trendyol/TY-ecomm-embed-multilingual-base-v1.2.0)
- **Dataset:** [Kaggle Dataset](https://kaggle.com/datasets/fb7bdc3f69c47bcdbc1ae2069d49ec67a143b8416449416ce04fd5c370317c37)

---

## 📝 Lisans & Teşekkür

Bu proje **Trendyol Teknofest Hackathon 2025** kapsamında geliştirilmiştir.

---

<div align="center">

**👨‍💻 Geliştirici:** [Portfolio Sahibi]

**📅 Tarih:** Ekim 2025

**🏅 Yarışma:** Trendyol Datathon & Hackathon 2025

</div>
