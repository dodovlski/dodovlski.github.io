# 🔍 Q&A System Based on Web Traffic Logs

## 📋 Proje Özeti

**Proje Türü:** Yapay Zeka Destekli Soru-Cevap Sistemi  
**Teknoloji Alanı:** NLP (Doğal Dil İşleme) • RAG (Retrieval-Augmented Generation) • Vektör Veritabanı  
**Geliştirme Dönemi:** Bireysel Proje

---

## 🎯 Problem Tanımı

Web sunucuları, günlük olarak büyük miktarda trafik verisi üretir. Bu veriler, sistem performansı, kullanıcı davranışları ve güvenlik açıkları hakkında değerli bilgiler içerir. Ancak, ham log verilerinden anlamlı bilgi çıkarmak teknik bilgi gerektiren karmaşık bir süreçtir.

**Bu proje**, Apache web trafik loglarını analiz eden ve doğal dil sorularına yanıt verebilen **AI destekli bir soru-cevap sistemi** geliştirmeyi amaçlamaktadır.

---

## 🏗️ Sistem Mimarisi

```
┌─────────────────────────────────────────────────────────────────────────┐
│                        Q&A SYSTEM ARCHITECTURE                          │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │  Log Data    │───▶│   Data       │───▶│   TF-IDF                 │  │
│  │  Generator   │    │   Cleaning   │    │   Vectorization          │  │
│  │  (Faker)     │    │   (Pandas)   │    │   (Scikit-learn)         │  │
│  └──────────────┘    └──────────────┘    └────────────┬─────────────┘  │
│                                                       │                 │
│                                                       ▼                 │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────────────┐  │
│  │   Answer     │◀───│  Response    │◀───│   FAISS                  │  │
│  │   Output     │    │  Generation  │    │   Vector Index           │  │
│  │              │    │  (T5 Model)  │    │   (Similarity Search)    │  │
│  └──────────────┘    └──────────────┘    └──────────────────────────┘  │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

---

## 🛠️ Kullanılan Teknolojiler

### Ana Framework & Kütüphaneler

| Teknoloji | Kullanım Amacı | Versiyon |
|-----------|----------------|----------|
| **Python** | Ana geliştirme dili | 3.12+ |
| **Pandas** | Veri işleme ve analiz | - |
| **Scikit-learn** | TF-IDF vektörizasyonu | - |
| **FAISS** | Yüksek boyutlu benzerlik araması | - |
| **Transformers (HuggingFace)** | T5 dil modeli entegrasyonu | - |
| **Faker** | Sentetik log verisi üretimi | - |

### AI/ML Modelleri & Algoritmalar

| Model/Algoritma | Rol |
|-----------------|-----|
| **TF-IDF** | Metin vektörizasyonu (Term Frequency-Inverse Document Frequency) |
| **FAISS IndexFlatL2** | L2 (Euclidean) mesafe tabanlı benzerlik araması |
| **T5-Base** | Text-to-Text dönüşüm ile cevap üretimi |
| **RAG Pattern** | Bilgi alma ve üretim bileşimi |

---

## 📂 Proje Yapısı

```
Q8A-Model-Based-on-Web-Traffic-Logs/
│
├── 📄 main.py                    # Ana uygulama giriş noktası
├── 📄 i_LogDataGenerator.py      # Apache log verisi üretici
├── 📓 ii_cleaning_logs.ipynb     # Veri temizleme notebook'u
├── 📄 iii_vectorization.py       # TF-IDF vektörizasyon modülü
├── 📄 iv_retrieval.py            # FAISS tabanlı benzer döküman getirme
├── 📄 ivv_generation.py          # T5 ile cevap üretimi
├── 📄 ivvv_qa_system.py          # Tam Q&A pipeline'ı
│
├── 📁 data/
│   ├── weblogdata.log            # Ham Apache log dosyası
│   ├── data.csv                  # İşlenmiş ara veri
│   ├── cleaned_data.csv          # Temizlenmiş final veri
│   └── cleaned_data_faiss.index  # FAISS vektör indeksi
│
└── 📁 images/                    # Proje görselleri
```

---

## 🔄 Veri İşleme Pipeline'ı

### 1️⃣ Log Verisi Üretimi (`i_LogDataGenerator.py`)

Apache formatında sentetik log verileri üretilir:

```python
# Üretilen log formatı örneği:
# 192.168.1.1 - - [15/Jan/2024:10:30:45 +0300] "GET /api/users HTTP/1.0" 200 5032 "-" "Mozilla/5.0..." 1234
```

**Üretilen Veri Alanları:**
- IP Adresi (Faker ile rastgele)
- Tarih & Saat
- HTTP Metodu (GET, POST, PUT, DELETE)
- URL Endpoint
- HTTP Durum Kodu (200, 403, 404, 500, 502, etc.)
- Yanıt Boyutu
- User Agent

### 2️⃣ Veri Temizleme (`ii_cleaning_logs.ipynb`)

Ham log verileri Pandas DataFrame'e dönüştürülür ve işlenir:

```python
# Regex ile log parsing
match = re.match(r'(\S+) - - \[(.*?)\] "(.*?) (.*?) (.*?)" (\d+) (\d+) "(.*?)" "(.*?)" (\d+)', line)

# Tarih/Saat formatı dönüşümü
weblogs['DATE&TIME'] = pd.to_datetime(weblogs['DATE&TIME'], format='%d/%b/%Y:%H:%M:%S %z')
```

**Kritik Dönüşüm:** Log verileri doğal dil cümlelerine dönüştürülür:

```python
"The client with IP address 192.168.1.1, sent and accessed the request method named GET, 
request to the /api/users, address at 10:30:45, on 2024-01-15, This request was responded 
with a 200 status code, and a size of 5032."
```

### 3️⃣ Vektörizasyon (`iii_vectorization.py`)

TF-IDF ile metin vektörleri oluşturulur ve FAISS indeksine kaydedilir:

```python
vectorizer = TfidfVectorizer()
tfidf_vectors = vectorizer.fit_transform(log_data['LOG_CONTENT'])
dense_vectors = tfidf_vectors.toarray().astype('float32')

index = faiss.IndexFlatL2(dense_vectors.shape[1])
index.add(dense_vectors)
faiss.write_index(index, index_file)
```

### 4️⃣ Benzer Döküman Getirme (`iv_retrieval.py`)

Kullanıcı sorusu vektörleştirilir ve en benzer k döküman bulunur:

```python
def retrieve_documents(query, vectorizer, index, documents, top_k=5):
    query_vector = vectorizer.transform([query]).toarray().astype('float32')
    distances, indices = index.search(query_vector, top_k)
    return [documents[i] for i in indices[0]]
```

### 5️⃣ Cevap Üretimi (`ivv_generation.py`)

T5 modeli ile context-aware cevap üretilir:

```python
from transformers import T5Tokenizer, T5ForConditionalGeneration

tokenizer = T5Tokenizer.from_pretrained('t5-base')
model = T5ForConditionalGeneration.from_pretrained('t5-base')

def generate_answer(query, context):
    input_text = f"question: {query} context: {context} </s>"
    input_ids = tokenizer.encode(input_text, return_tensors="pt")
    output = model.generate(input_ids)
    return tokenizer.decode(output[0], skip_special_tokens=True)
```

---

## 💡 RAG (Retrieval-Augmented Generation) Mimarisi

Bu proje, modern NLP'de yaygın kullanılan **RAG** desenini uygular:

```
┌─────────────────────────────────────────────────────────────┐
│                    RAG WORKFLOW                              │
│                                                              │
│   User Query ──▶ Vectorize ──▶ FAISS Search ──▶ Top-K Docs  │
│                                      │                       │
│                                      ▼                       │
│                              Context Generation              │
│                                      │                       │
│                                      ▼                       │
│                    T5 Model (Query + Context) ──▶ Answer    │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

**RAG'in Avantajları:**
- ✅ Dil modelinin "halüsinasyon" yapma riskini azaltır
- ✅ Gerçek veriye dayalı, doğrulanabilir cevaplar üretir
- ✅ Güncel bilgiye erişim sağlar (model yeniden eğitilmeden)

---

## 📊 Performans Metrikleri

| Metrik | Değer |
|--------|-------|
| **Doğruluk Oranı** | ~%64 |
| **Ortalama Yanıt Süresi** | ~620 ms |
| **Top-K Retrieval** | 5 döküman |

---

## 🚀 Örnek Kullanım

```bash
python main.py
```

```
Enter Question: When did the server give an error?
Question: When did the server give an error?
Answer: The server gave an error with error code 500 on 2023-06-15
Elapsed Time: 0.6234 seconds
```

**Örnek Sorular:**
- "Which IP address made the most requests?"
- "When did we get 500 errors?"
- "What endpoints were accessed with POST method?"
- "Show me the 404 error logs"

---

## 🧩 Karşılaşılan Zorluklar & Çözümler

| Zorluk | Çözüm |
|--------|-------|
| Apache log veri seti bulunamadı | Faker ile sentetik veri üretimi |
| FAISS float32 tip uyumsuzluğu | `astype('float32')` ile dönüşüm |
| datetime64[ns] → int32 dönüşüm hatası | Önce int64'e, sonra hedef tipe dönüşüm |
| Log verilerinin doğal dil sorgulaması | Her log kaydının cümle formatına dönüştürülmesi |

---

## 🔮 Gelecek Geliştirmeler

- [ ] **BERT/RoBERTa embedding** ile daha anlamlı vektör temsilleri
- [ ] **Kullanıcı arayüzü** (Streamlit/Gradio) entegrasyonu
- [ ] **FAISS IVF/PQ** konfigürasyonları ile ölçeklenebilirlik
- [ ] **Fine-tuned T5** modeli ile domain-specific cevaplar
- [ ] **Real-time log streaming** desteği

---

## 🎓 Öğrenilen Beceriler

- 🔹 **Web Traffic Log Analizi** - Apache log formatı parsing ve temizleme
- 🔹 **NLP Pipeline Geliştirme** - End-to-end metin işleme
- 🔹 **Vektör Veritabanları** - FAISS indeksleme ve benzerlik araması
- 🔹 **Transformer Modelleri** - T5 ile sequence-to-sequence üretim
- 🔹 **RAG Mimarisi** - Retrieval ve generation kombinasyonu

---

## 🔗 Teknoloji Stack Özeti

```
┌────────────────────────────────────────────────────────┐
│  Data Layer      │  Pandas • RegEx • Faker            │
├────────────────────────────────────────────────────────┤
│  ML Layer        │  Scikit-learn (TF-IDF)             │
├────────────────────────────────────────────────────────┤
│  Vector DB       │  FAISS (IndexFlatL2)               │
├────────────────────────────────────────────────────────┤
│  LLM Layer       │  HuggingFace Transformers (T5)     │
├────────────────────────────────────────────────────────┤
│  Architecture    │  RAG Pattern                       │
└────────────────────────────────────────────────────────┘
```

---

**📌 Not:** Bu proje, web log verilerinden yapay zeka destekli bilgi çıkarımının pratik bir uygulamasını göstermektedir. RAG mimarisi sayesinde, sistem gerçek log verilerine dayalı, doğrulanabilir cevaplar üretebilmektedir.
