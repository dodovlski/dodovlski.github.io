# 🎬 Content-Based Movie Recommendation System

## 📋 Proje Özeti

Bu proje, makine öğrenmesi algoritmaları kullanarak içerik tabanlı (Content-Based) bir film öneri sistemi geliştirmektedir. Kullanıcılar bir film seçtiğinde, sistem benzer filmleri bularak öneriler sunar ve TMDb API üzerinden film posterlerini görüntüler.

---

## 🎯 Proje Amacı

- Kullanıcıların izledikleri veya beğendikleri filmlere benzer filmler keşfetmelerini sağlamak
- İçerik tabanlı filtreleme yöntemiyle kişiselleştirilmiş öneriler sunmak
- Modern ve kullanıcı dostu bir web arayüzü ile öneri sistemini erişilebilir kılmak

---

## 🛠️ Kullanılan Teknolojiler

| Kategori | Teknoloji |
|----------|-----------|
| **Programlama Dili** | Python 3.12+ |
| **Veri İşleme** | Pandas, NumPy |
| **Makine Öğrenmesi** | Scikit-learn |
| **Doğal Dil İşleme** | NLTK (Natural Language Toolkit) |
| **Web Framework** | Streamlit |
| **API** | TMDb (The Movie Database) API |
| **Veri Serileştirme** | Pickle |
| **Görselleştirme** | Matplotlib |

---

## 📊 Veri Seti

- **Kaynak:** TMDB All Movies Dataset
- **Boyut:** 952,877 film kaydı
- **Özellikler:** 25 farklı sütun içermektedir

### Kullanılan Özellikler:
| Özellik | Açıklama |
|---------|----------|
| `imdb_id` | IMDb kimlik numarası |
| `title` | Film başlığı |
| `overview` | Film özeti/açıklaması |
| `genres` | Film türleri |
| `cast` | Oyuncu kadrosu |
| `director` | Yönetmen |
| `writers` | Senaryo yazarları |
| `tagline` | Film sloganı |
| `production_companies` | Yapımcı şirketler |

---

## 🔬 Metodoloji

### 1. Veri Ön İşleme (Data Preprocessing)

```python
# Gereksiz sütunların çıkarılması
new_movies = movies[['imdb_id','title','overview','genres','cast',
                     'director','writers','tagline','production_companies']]

# Eksik verilerin doldurulması
new_movies['overview'].fillna('No overview available', inplace=True)
new_movies['genres'].fillna('Unknown', inplace=True)
new_movies['cast'].fillna('Unknown', inplace=True)
# ... diğer sütunlar için aynı işlem
```

### 2. Feature Engineering

- **Tokenizasyon:** Metin verileri kelimelere ayrıştırıldı
- **Boşluk Temizleme:** İsimler arasındaki boşluklar kaldırıldı (ör. "Aki Kaurismaki" → "AkiKaurismaki")
- **Tags Oluşturma:** Tüm özellikler tek bir "tags" sütununda birleştirildi

```python
new_movies['tags'] = new_movies['overview'] + new_movies['genres'] + 
                     new_movies['cast'] + new_movies['director'] + 
                     new_movies['writers'] + new_movies['tagline'] + 
                     new_movies['production_companies']
```

### 3. Metin Normalizasyonu

- **Lowercase Dönüşümü:** Tüm karakterler küçük harfe çevrildi
- **Stemming:** NLTK PorterStemmer kullanılarak kelimeler köklerine indirgendi

```python
from nltk.stem import PorterStemmer
ps = PorterStemmer()

def stems(text):
    l = []
    for i in text.split():
        l.append(ps.stem(i))
    return " ".join(l)

new_df['tags'] = new_df['tags'].apply(stems)
```

### 4. Vektörizasyon (Feature Extraction)

- **CountVectorizer:** Bag-of-Words modeli ile metin vektörleştirmesi
- **Maksimum Özellik:** 5000 kelime
- **Stop Words:** İngilizce stop words filtrelendi

```python
from sklearn.feature_extraction.text import CountVectorizer
cv = CountVectorizer(max_features=5000, stop_words='english')
vector = cv.fit_transform(new_df['tags']).toarray()
```

### 5. Benzerlik Hesaplama

- **Cosine Similarity:** Film vektörleri arasındaki açısal benzerlik hesaplandı
- **Sonuç Matrisi:** 7870 x 7870 boyutunda benzerlik matrisi oluşturuldu

```python
from sklearn.metrics.pairwise import cosine_similarity
sim = cosine_similarity(vector)
```

---

## 📈 Model Değerlendirmesi

### Öneri Fonksiyonu

```python
def recommend(movie):
    index = new_df[new_df['title'] == movie].index[0]
    distances = sorted(list(enumerate(sim[index])), reverse=True, key=lambda x: x[1])
    
    recommended_movies = []
    for i in distances[1:6]:
        recommended_movies.append(new_df.iloc[i[0]].title)
    return recommended_movies
```

### Örnek Sonuçlar ("Shine" filmi için):

| Önerilen Film | Benzerlik Skoru |
|--------------|-----------------|
| Jarhead | 0.346 |
| The Good German | 0.326 |
| Punisher: War Zone | 0.315 |
| Objective: 500 Million | 0.314 |
| Marooned in Iraq | 0.312 |

### NDCG@5 Skoru: **1.0** ✅

---

## 🖥️ Web Arayüzü (Streamlit)

### Özellikler:
- Dropdown menü ile film seçimi
- "Find Recommendation" butonu ile öneri alma
- TMDb API entegrasyonu ile poster görüntüleme
- 5 kolon düzeninde görsel öneri sunumu

### Uygulama Görünümü:

![Movie Selection](Ekran%20Görüntüleri/Ekran%20görüntüsü%202024-07-11%20162733.png)
*Film seçim ekranı*

![Recommendations](Ekran%20Görüntüleri/Ekran%20görüntüsü%202024-07-11%20162803.png)
*Öneri sonuçları ve posterler*

---

## 📁 Proje Yapısı

```
ContentBased-Movie-Recommended-System/
│
├── 📓 New Recommended System.ipynb    # Model geliştirme notebook'u
├── 🐍 app.py                          # Streamlit web uygulaması
├── 📝 setup.py                        # Paket kurulum dosyası
├── 📋 requirements.txt                # Bağımlılıklar
├── 📖 README.md                       # Proje dokümantasyonu
│
├── 📂 artificats/                     # Model dosyaları
│   ├── movie_list.pkl                 # Film listesi (serialized)
│   └── similarity.pkl                 # Benzerlik matrisi (serialized)
│
├── 📂 movie_data/                     # Veri seti
│   └── TMDB_all_movies.csv            # Ham veri
│
├── 📂 Ekran Görüntüleri/              # Uygulama ekran görüntüleri
│   ├── Ekran görüntüsü 2024-07-11 162733.png
│   ├── Ekran görüntüsü 2024-07-11 162803.png
│   ├── Ekran görüntüsü 2024-07-11 162842.png
│   └── Ekran görüntüsü 2024-07-11 162902.png
│
└── 📂 src/                            # Kaynak kod modülleri
    └── __init__.py
```

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler:
```bash
pip install streamlit
pip install pandas numpy
pip install scikit-learn
pip install nltk
pip install requests
```

### Çalıştırma:
```bash
streamlit run app.py
```

---

## 🔑 Temel Öğrenimler ve Kazanımlar

1. **İçerik Tabanlı Filtreleme:** Collaborative filtering'den farklı olarak kullanıcı davranışına değil, içerik özelliklerine dayalı öneri sistemi geliştirme deneyimi
   
2. **NLP Pipeline:** Metin ön işleme, stemming, vektörizasyon gibi NLP tekniklerinin pratik uygulaması

3. **Cosine Similarity:** Yüksek boyutlu vektörler arasında benzerlik hesaplama

4. **Streamlit:** Hızlı ve etkili web arayüzü geliştirme

5. **API Entegrasyonu:** TMDb API ile harici veri kaynağından gerçek zamanlı veri çekme

6. **Model Serialization:** Pickle kullanarak büyük model dosyalarının serileştirilmesi

---

## 📊 Teknik Metrikler

| Metrik | Değer |
|--------|-------|
| Toplam Film Sayısı | ~950,000 |
| İşlenen Film Sayısı | 7,870 |
| Feature Boyutu | 5,000 kelime |
| Benzerlik Matrisi | 7870 x 7870 |
| NDCG@5 | 1.0 |

---

## 🔮 Gelecek Geliştirmeler

- [ ] Hybrid öneri sistemi (Content + Collaborative)
- [ ] Kullanıcı profili ve tercih kaydetme
- [ ] Daha büyük veri seti ile eğitim
- [ ] TF-IDF vektörizasyon deneyimi
- [ ] Deep Learning tabanlı embedding (Word2Vec, BERT)
- [ ] Öneri açıklamaları (Explainable AI)

---

## 👨‍💻 Geliştirici Bilgileri

**Proje Tarihi:** Temmuz 2024

**GitHub:** [Content-Based Movie Recommendation System](https://github.com/username/ContentBased-Movie-Recommended-System)

---

## 📜 Lisans

Bu proje eğitim amaçlı geliştirilmiştir.

---

*Bu proje, makine öğrenmesi ve doğal dil işleme tekniklerini kullanarak gerçek dünya problemlerine çözüm üretme becerilerini göstermektedir.*
