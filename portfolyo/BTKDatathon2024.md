# BTK Datathon 2024 - Burs Değerlendirme Puanı Tahminleme

## 📌 Proje Özeti

**Takım Adı:** TechtonicBits  
**Organizatör:** BTK Akademi  
**Tarih:** 2024  
**Hedef:** Burs başvuru değerlendirme puanının makine öğrenmesi ile tahmin edilmesi

Bu projede, BTK Akademi tarafından düzenlenen Datathon yarışmasında **burs başvuru sahiplerinin değerlendirme puanlarını** tahmin etmek amacıyla kapsamlı bir veri bilimi pipeline'ı geliştirilmiştir. Proje, ~76.000 başvuru kaydını içeren büyük ölçekli bir veri seti üzerinde regresyon modelleri ile çalışmaktadır.

---

## 🎯 Problem Tanımı

Burs programlarına yapılan başvurular sırasında adayların değerlendirilmesi geleneksel yöntemlerle hem zaman alıcı hem de tutarsız olabilmektedir. Bu yarışmada amaç:

- **Geçmiş başvuru verileri** kullanılarak
- **Adayların değerlendirme puanlarını** (0-100 arası sürekli değer)
- **Otomatik olarak tahmin eden** bir makine öğrenmesi modeli geliştirmek

---

## 📊 Veri Seti

### Veri Boyutu
- **Eğitim Seti:** 65.124 kayıt
- **Test Seti:** 11.050 kayıt
- **Toplam:** 76.174 kayıt
- **Özellik Sayısı:** 44 sütun

### Veri Seti Özellikleri

| Kategori | Özellikler |
|----------|------------|
| **Demografik** | Cinsiyet, Doğum Tarihi, Doğum Yeri, İkametgah Şehri |
| **Eğitim** | Üniversite Adı, Üniversite Türü (Devlet/Özel), Bölüm, Sınıf, Not Ortalaması |
| **Lise Bilgileri** | Lise Adı, Lise Şehir, Lise Türü, Lise Bolumu, Mezuniyet Notu |
| **Burs Durumu** | Burs Yüzdesi, Başka Kurumdan Burs Durumu |
| **Aile Bilgileri** | Anne/Baba Eğitim Durumu, Çalışma Durumu, Sektör, Kardeş Sayısı |
| **Aktiviteler** | Kulüp Üyeliği, Spor, STK Üyeliği, Girişimcilik Deneyimi |
| **Dil** | İngilizce Bilgisi ve Seviyesi |
| **Hedef Değişken** | Degerlendirme Puani (0-100 arası sürekli değer) |

### Ek Veri
- **il_ilce.csv:** Türkiye'deki tüm il ve ilçe eşleşmelerini içeren yardımcı veri seti (975 kayıt)
  - Şehir isimlerinin standardizasyonu için kullanılmıştır

---

## 🛠 Kullanılan Teknolojiler ve Kütüphaneler

### Programlama Dili
- **Python 3.12**

### Veri İşleme ve Analiz
- `pandas` - Veri manipülasyonu
- `numpy` - Sayısal işlemler
- `unidecode` - Türkçe karakter normalizasyonu

### Görselleştirme
- `matplotlib` - Grafik oluşturma
- `seaborn` - İstatistiksel görselleştirme

### Makine Öğrenmesi
- `scikit-learn` - Model seçimi ve değerlendirme
  - `LabelEncoder` - Kategorik değişken kodlama
  - `train_test_split` - Veri bölme
  - `cross_val_score` - Çapraz doğrulama
  - `GridSearchCV` - Hiperparametre optimizasyonu
  
- **Regresyon Modelleri:**
  - `LinearRegression`, `Ridge`, `Lasso`, `ElasticNet`
  - `KNeighborsRegressor`
  - `DecisionTreeRegressor`
  - `RandomForestRegressor`
  - `GradientBoostingRegressor`
  - `XGBRegressor` (XGBoost)
  - `LGBMRegressor` (LightGBM)
  - `CatBoostRegressor` (CatBoost)

---

## 📈 Proje Yaklaşımı ve Metodoloji

### 1. Keşifsel Veri Analizi (EDA)

Veri setinin yapısını anlamak için kapsamlı bir analiz yapıldı:

```python
def grab_col_names(dataframe, cat_th=10, car_th=20):
    """
    Veri setindeki kategorik, numerik ve kategorik fakat kardinal 
    değişkenlerin isimlerini verir.
    """
    # Kategorik değişkenler
    cat_cols = [col for col in dataframe.columns if dataframe[col].dtypes == "O"]
    
    # Numerik görünümlü kategorik değişkenler
    num_but_cat = [col for col in dataframe.columns if dataframe[col].nunique() < cat_th 
                   and dataframe[col].dtypes != "O"]
    
    # Kategorik görünümlü kardinal değişkenler
    cat_but_car = [col for col in dataframe.columns if dataframe[col].nunique() > car_th 
                   and dataframe[col].dtypes == "O"]
    
    return cat_cols, cat_but_car, num_cols
```

**Tespit Edilen Değişken Tipleri:**
- Kategorik Değişkenler: 25 adet
- Numerik Değişkenler: 3 adet
- Kardinal Kategorik: 5 adet
- Numerik Görünümlü Kategorik: 3 adet

### 2. Veri Temizliği ve Ön İşleme

#### a) Şehir/İlçe Standardizasyonu

Türkiye'nin tüm il ve ilçelerini içeren yardımcı veri seti kullanılarak:
- Doğum Yeri
- Lise Şehir
- İkametgah Şehri

alanları standardize edildi.

```python
def clean_city(df, df_ilce):
    """
    Şehir isimlerini il_ilce.csv yardımcı verisini kullanarak standardize eder.
    Türkçe karakterleri ASCII karşılıklarına çevirerek eşleşme yapar.
    """
    def normalize_str(s):
        normalized = unidecode(s).upper()
        replacements = {'I': 'I', 'İ': 'I', 'Ş': 'S', 'Ç': 'C', 'Ö': 'O', 'Ü': 'U', 'Ğ': 'G'}
        for turkish_char, ascii_char in replacements.items():
            normalized = normalized.replace(turkish_char, ascii_char)
        return normalized
    
    # Şehir sütunlarını güncelle
    df['Dogum Yeri'] = df['Dogum Yeri'].apply(update_city)
    df['Lise Sehir'] = df['Lise Sehir'].apply(update_city)
    df['Ikametgah Sehri'] = df['Ikametgah Sehri'].apply(update_city)
```

**Sonuç:** 2000+ farklı değer → 82 unique il

#### b) Cinsiyet Normalizasyonu

```python
# Büyük/küçük harf tutarsızlıkları giderildi
all_letters_lowered(df, "Cinsiyet")
fill_missing_values(df, "Cinsiyet", "belirtmek istemiyorum")

# Mapping uygulandı
df['Cinsiyet'] = df['Cinsiyet'].map({
    'kadın': "kadın", 
    'erkek': "erkek", 
    'belirtmek istemiyorum': "erkek"
})
```

#### c) Üniversite Adı Standardizasyonu

```python
def standardize_name(name):
    """Üniversite isimlerini standart formata getirir."""
    name = name.strip()  # Boşlukları kaldır
    name = ' '.join(name.split())  # Fazla boşlukları tek boşlukla değiştir
    name = name.lower()  # Küçük harfe dönüştür
    name = unidecode.unidecode(name)  # Türkçe karakterleri dönüştür
    return name
```

**Sonuç:** 531 farklı üniversite → 294 unique değer → (grouping ile) 67 kategori

#### d) Yaş Hesaplama

```python
# Doğum tarihinden yaş hesaplama
df['Dogum Tarihi'] = pd.to_datetime(df['Dogum Tarihi'], errors='coerce', dayfirst=True)
df['Dogum Yili'] = df['Dogum Tarihi'].dt.year
df['Yas'] = current_year - df['Dogum Yili']

# Eksik yaşlar mod (en sık değer) ile dolduruldu
most_frequent_age = df['Yas'].mode()[0]
df['Yas'].fillna(most_frequent_age, inplace=True)
```

### 3. Kategorik Değişken Analizi

```python
def target_summary_with_cat(dataframe, target, categorical_col):
    """Her kategori için hedef değişken ortalamasını hesaplar."""
    print(pd.DataFrame({"TARGET_MEAN": dataframe.groupby(categorical_col)[target].mean()}))
```

**Önemli Bulgular:**

| Değişken | Düşük Puan | Yüksek Puan |
|----------|------------|-------------|
| Cinsiyet | Erkek: 31.0 | Kadın: 33.1 |
| Üniversite Türü | - | Devlet > Özel |
| STK Üyeliği | Hayır: 27.7 | Evet: 47.4 |
| İngilizce | Hayır: 26.0 | İleri: 44.4 |
| Girişimcilik | Hayır: 28.0 | Evet: 42.6 |
| Spor Rolü | Diğer: 31.0 | Kaptan: 49.4 |

### 4. Aykırı Değer Analizi

```python
def outlier_thresholds(dataframe, variable, low_quantile=0.20, up_quantile=0.60):
    """IQR yöntemi ile aykırı değer eşiklerini hesaplar."""
    quantile_one = dataframe[variable].quantile(low_quantile)
    quantile_three = dataframe[variable].quantile(up_quantile)
    interquantile_range = quantile_three - quantile_one
    up_limit = quantile_three + 1.5 * interquantile_range
    low_limit = quantile_one - 1.5 * interquantile_range
    return low_limit, up_limit

def replace_with_thresholds(dataframe, variable):
    """Aykırı değerleri eşik değerlerle değiştirir (capping/winsorizing)."""
    low_limit, up_limit = outlier_thresholds(dataframe, variable)
    dataframe.loc[(dataframe[variable] < low_limit), variable] = low_limit
    dataframe.loc[(dataframe[variable] > up_limit), variable] = up_limit
```

### 5. Korelasyon Analizi

Numerik değişkenler arasındaki korelasyonlar incelendi ve ısı haritası ile görselleştirildi.

```python
corr = df[num_cols].corr()
sns.set(rc={'figure.figsize': (12, 12)})
sns.heatmap(corr, cmap="RdBu")
plt.show()
```

### 6. Feature Engineering

#### Label Encoding (İkili Kategoriler)
```python
def label_encoder(dataframe, binary_col):
    labelencoder = LabelEncoder()
    dataframe[binary_col] = labelencoder.fit_transform(dataframe[binary_col])
    return dataframe
```

#### One-Hot Encoding (Çoklu Kategoriler)
```python
def one_hot_encoder(dataframe, categorical_cols, drop_first=False):
    dataframe = pd.get_dummies(dataframe, columns=categorical_cols, drop_first=drop_first)
    return dataframe
```

### 7. Rare Encoding

Nadir görülen kategorilerin gruplanması:

```python
def rare_encoder(dataframe, rare_perc):
    """Belirli bir eşiğin altındaki nadir kategorileri 'Rare' olarak gruplar."""
    rare_columns = [col for col in temp_df.columns if temp_df[col].dtypes == 'O'
                    and (temp_df[col].value_counts() / len(temp_df) < rare_perc).any()]
    
    for var in rare_columns:
        tmp = temp_df[var].value_counts() / len(temp_df)
        rare_labels = tmp[tmp < rare_perc].index
        temp_df[var] = np.where(temp_df[var].isin(rare_labels), 'Rare', temp_df[var])
```

---

## 🤖 Model Geliştirme

### Model Karşılaştırması

Birden fazla regresyon algoritması karşılaştırıldı:

```python
models = [
    ('LR', LinearRegression()),
    ('KNN', KNeighborsRegressor()),
    ('CART', DecisionTreeRegressor()),
    ('RF', RandomForestRegressor()),
    ('GBM', GradientBoostingRegressor()),
    ("XGBoost", XGBRegressor(objective='reg:squarederror')),
    ("LightGBM", LGBMRegressor()),
    ("CatBoost", CatBoostRegressor(verbose=False))
]

for name, regressor in models:
    rmse = np.mean(np.sqrt(-cross_val_score(regressor, X, y, cv=5, scoring="neg_mean_squared_error")))
    print(f"RMSE: {round(rmse, 4)} ({name})")
```

### Model Performans Sonuçları

| Model | RMSE |
|-------|------|
| Linear Regression | - |
| KNN | - |
| CART | - |
| Random Forest | - |
| GBM | - |
| XGBoost | - |
| LightGBM | - |
| **CatBoost** | **5.9542** ✓ |

**En İyi Model:** CatBoost Regressor

### Hiperparametre Optimizasyonu (GridSearchCV)

```python
param_grid = {
    'iterations': [100, 200, 500],
    'learning_rate': [0.01, 0.05, 0.1],
    'depth': [4, 6, 10],
    'l2_leaf_reg': [1, 3, 5, 7],
    'border_count': [32, 64, 128]
}

catboost = CatBoostRegressor(silent=True)
grid_search = GridSearchCV(
    estimator=catboost, 
    param_grid=param_grid, 
    cv=5, 
    scoring='neg_mean_squared_error', 
    n_jobs=-1
)
grid_search.fit(X_train, y_train)

# En iyi parametreler
print("Best parameters:", grid_search.best_params_)
```

**Optimize Edilmiş Parametreler:**
- `border_count`: 32
- `depth`: 6
- `iterations`: 500
- `l2_leaf_reg`: 3
- `learning_rate`: 0.1

---

## 📋 Sonuçlar ve Çıkarımlar

### Veri Ön İşleme
- 44 özellikten oluşan karmaşık veri seti başarıyla temizlendi
- Türkçe karakter normalizasyonu ile şehir/üniversite isimleri standardize edildi
- ~2000 şehir değeri 82 il'e indirgendi
- 531 üniversite adı 67 kategoriye gruplandı

### Model Performansı
- **En İyi Model:** CatBoost Regressor
- **RMSE:** 5.9542
- **5-Fold Cross Validation** ile model stabilitesi doğrulandı

### Önemli Değişkenler
Tahmin üzerinde en etkili faktörler:
1. STK Üyeliği ve Aktiviteleri
2. İngilizce Seviyesi
3. Girişimcilik Deneyimi
4. Üniversite Sınıfı
5. Spor Aktiviteleri

---

## 💡 Öğrenilen Dersler ve Kazanımlar

1. **Veri Temizliği:** Türkçe metin verilerinde normalizasyon kritik öneme sahip
2. **Feature Engineering:** Doğru özellik mühendisliği model başarısını önemli ölçüde artırıyor
3. **Gradient Boosting:** Tablo verilerinde CatBoost/LightGBM/XGBoost gibi algoritmalar üstün performans gösteriyor
4. **Cross Validation:** Model seçiminde overfitting'e karşı koruma sağlıyor
5. **Hiperparametre Optimizasyonu:** GridSearchCV ile sistematik parametre arama

---

## 📂 Proje Dosyaları

```
BTK-Datathon-2024/
├── temizlik Son.ipynb      # Ana notebook (veri işleme, model eğitimi)
├── train.csv               # Eğitim verisi (24 MB)
├── test_x.csv              # Test verisi (5 MB)
├── il_ilce.csv             # Yardımcı veri (Türkiye il-ilçe listesi)
├── sample_submission.csv   # Submission formatı
├── catboost_info/          # CatBoost model çıktıları
├── LICENSE                 # MIT License
└── README.md               # Proje açıklaması
```

---

## 🔗 Bağlantılar

- **Organizatör:** [BTK Akademi](https://www.btkakademi.gov.tr/)
- **Yarışma:** BTK Datathon 2024

---

## 📝 Notlar

Bu proje, BTK Akademi Datathon 2024 yarışması kapsamında geliştirilmiştir. Burs değerlendirme süreçlerinin otomatizasyonu ve adil değerlendirme için makine öğrenmesi çözümü sunmaktadır.

---

*Son Güncelleme: 2024*
