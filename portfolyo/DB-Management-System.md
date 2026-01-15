# 🎓 Educational Insights Database

## Proje Özeti
Öğrencilerin demografik, eğitimsel ve ders dışı aktivite verilerini analiz etmek amacıyla tasarlanmış kapsamlı bir veritabanı yönetim sistemi. Bu proje, veritabanı tasarım ilkelerini, normalizasyon tekniklerini ve SQL sorgulama becerilerini uygulayarak gerçek dünya verilerinden anlamlı içgörüler elde etmeyi hedeflemektedir.

---

## 📋 Proje Bilgileri

| Özellik | Detay |
|---------|-------|
| **Proje Türü** | Veritabanı Yönetim Sistemi (Database Management System) - Dönem Projesi |
| **Geliştirme Dönemi** | Akademik Dönem Projesi |
| **Veri Seti Boyutu** | 65,125 kayıt, 35+ sütun |
| **Kapsam** | Eğitim analitiği, öğrenci demografisi, burs yönetimi |

---

## 🛠️ Kullanılan Teknolojiler

### Veritabanı & Modelleme
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **MySQL** | İlişkisel veritabanı yönetim sistemi |
| **MySQL Workbench** | ER diyagramı tasarımı ve veritabanı modelleme |
| **SQL** | Veri sorgulama, agregasyon ve analiz |

### Veri İşleme & Analiz
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **Python 3.x** | Veri ön işleme ve temizleme |
| **Pandas** | Veri manipülasyonu ve analiz |
| **Jupyter Notebook** | Etkileşimli veri analizi ortamı |

---

## 🏗️ Veritabanı Mimarisi

### Entity-Relationship Model (ER Diyagramı)

Veritabanı, **7 ana tablo** etrafında normalize edilmiş bir yapıda tasarlanmıştır:

```
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│    KISILER      │────▶│  AILE_BILGILERI      │     │   UNIVERSITELER │
│   (Students)    │     │  (Family Details)    │     │  (Universities) │
├─────────────────┤     ├──────────────────────┤     ├─────────────────┤
│ • id (PK)       │     │ • id (PK)            │     │ • id (PK)       │
│ • Cinsiyet      │     │ • Anne_Egitim        │     │ • Universite_Adi│
│ • Dogum_Yeri    │     │ • Anne_Calisma       │     │ • Universite_Turu│
│ • Ikametgah     │     │ • Anne_Sektor        │     │ • Bolum         │
│ • Dogum_Yili    │     │ • Baba_Egitim        │     │ • Not_Ort       │
│ • Yas           │     │ • Baba_Calisma       │     └─────────────────┘
└─────────────────┘     │ • Baba_Sektor        │
         │              │ • Kardes_Sayisi      │
         │              └──────────────────────┘
         │
         ▼
┌─────────────────┐     ┌──────────────────────┐     ┌─────────────────┐
│     BURSLAR     │     │ AKTIVITELER_KULUPLER │     │ DIL_YETKINLIKLERI│
│ (Scholarships)  │     │ (Activities & Clubs) │     │(Language Skills)│
├─────────────────┤     ├──────────────────────┤     ├─────────────────┤
│ • id (PK)       │     │ • id (PK)            │     │ • id (PK)       │
│ • Burs_Yuzdesi  │     │ • Kulup_Ismi         │     │ • Ingilizce     │
│ • Burs_Aralik   │     │ • Spor_Rolu          │     └─────────────────┘
└─────────────────┘     │ • STK_Uyelik         │
                        │ • Girisimcilik       │
                        └──────────────────────┘
```

### Tablo Detayları

#### 1. Kisiler (Öğrenci Demografisi)
- **Primary Key:** `id`
- **Alanlar:** Cinsiyet, Doğum Yeri, İkametgah Şehri, Doğum Yılı, Yaş
- **Amaç:** Öğrenci temel demografik bilgilerini normalize şekilde saklar

#### 2. Universiteler (Üniversite Bilgileri)
- **Primary Key:** `id`
- **Alanlar:** Üniversite Adı, Üniversite Türü (Devlet/Özel), Bölüm, Not Ortalaması
- **İlişki:** Kisiler tablosu ile 1:1 ilişki

#### 3. Burslar (Burs Bilgileri)
- **Primary Key:** `id`
- **Alanlar:** Burs Yüzdesi, Burs Aralığı (0-25%, 25-50%, 50-75%, 75-100%)
- **Özellik:** Burslu öğrenci analizleri için optimize edilmiş

#### 4. Aile_Bilgileri (Aile Demografisi)
- **Primary Key:** `id`
- **Alanlar:** Anne/Baba Eğitim Durumu, Çalışma Durumu, Çalışma Sektörü, Kardeş Sayısı
- **Amaç:** Sosyo-ekonomik analizler için aile bilgilerini saklar

#### 5. Aktiviteler_Kulupler (Ders Dışı Aktiviteler)
- **Primary Key:** `id`
- **Alanlar:** Kulüp Üyeliği, Spor Rolü, STK Üyeliği, Girişimcilik Deneyimi
- **Amaç:** Öğrenci sosyal aktivite verilerini takip eder

#### 6. Dil_Yetkinlikleri (Dil Becerileri)
- **Primary Key:** `id`
- **Alanlar:** İngilizce Bilgisi (Evet/Hayır)
- **Genişletilebilirlik:** Ek dil yetkinlikleri için hazır yapı

---

## 🔧 Veri Ön İşleme

### Python ile Veri Temizleme

Projede, ham veri setini veritabanına aktarmadan önce kapsamlı bir temizleme süreci uygulanmıştır:

```python
# Veri temizleme fonksiyonları
def how_many_types(dataframe, col_name):
    """Sütundaki farklı veri tiplerini tespit eder"""
    diff_types = set(dataframe[col_name].apply(type))
    num_of_diff_types = len(diff_types)
    print(f"Sütunda {num_of_diff_types} farklı veri tipi var: {diff_types}")

def all_letters_lowered(dataframe, col_name):
    """Tüm string değerleri küçük harfe çevirir - Tutarlılık için"""
    dataframe[col_name] = dataframe[col_name].str.lower()

def values_and_nulls(dataframe, col_name):
    """Eşsiz değerleri ve NaN sayısını analiz eder"""
    print(dataframe[col_name].value_counts())
    print("NaN: ", dataframe[col_name].isnull().sum())
```

### Temizleme İşlemleri
- ✅ **Harf Standardizasyonu:** Tüm string değerler küçük harfe dönüştürüldü
- ✅ **Null Değer Analizi:** Her sütundaki eksik veri oranları belirlendi
- ✅ **Tip Tutarlılığı:** Mixed type sütunlar düzeltildi
- ✅ **Gereksiz Sütunlar:** Lise Adı, Lise Şehri, Lise Türü gibi analiz dışı sütunlar kaldırıldı

---

## 📊 Veri Seti Özellikleri

### Veri Boyutu
| Metrik | Değer |
|--------|-------|
| Toplam Kayıt | **65,125** |
| Orijinal Sütun Sayısı | **35** |
| İşlenmiş Sütun Sayısı | **32** |
| Veri Dosyası Boyutu | ~16.7 MB |

### Veri Kategorileri

| Kategori | Sütun Sayısı | Örnek Alanlar |
|----------|--------------|---------------|
| Demografik | 6 | Cinsiyet, Doğum Yeri, Yaş |
| Akademik | 5 | Üniversite, Bölüm, Not Ortalaması |
| Aile | 7 | Anne/Baba Eğitim ve Çalışma Durumu |
| Burs | 4 | Burs Yüzdesi, Burs Durumu |
| Aktivite | 8 | Kulüp, Spor, STK, Girişimcilik |
| Başvuru | 2 | Başvuru Yılı, Değerlendirme Puanı |

---

## 📈 SQL Sorgu Örnekleri

### 1. Şehre Göre Ortalama Not Analizi
```sql
SELECT 
    Ikametgah_Sehri,
    AVG(Universite_Not_Ortalamasi) AS Ortalama_Not
FROM Kisiler
JOIN Universiteler ON Kisiler.id = Universiteler.Kisiler_id
GROUP BY Ikametgah_Sehri
ORDER BY Ortalama_Not DESC;
```

### 2. Kulüp Üyelik İstatistikleri
```sql
SELECT 
    COUNT(*) AS Kulup_Uye_Sayisi
FROM AktivitelerVeKulupler
WHERE Girisimcilik_Kulupleri_Tarzi = 'evet';
```

### 3. Tam Burslu Öğrenci Yüzdesi
```sql
SELECT 
    (COUNT(*) * 100.0 / (SELECT COUNT(*) FROM Burslar)) AS Tam_Burs_Yuzdesi
FROM Burslar
WHERE Burs_Yuzdesi = 100;
```

### 4. Ebeveyn Eğitim Durumuna Göre Öğrenci Dağılımı
```sql
SELECT 
    Anne_Egitim_Durumu,
    COUNT(*) AS Ogrenci_Sayisi
FROM Aile_Bilgileri
GROUP BY Anne_Egitim_Durumu
ORDER BY Ogrenci_Sayisi DESC;
```

---

## 🎯 Proje Kazanımları

### Teknik Beceriler
- ✅ **Veritabanı Normalizasyonu:** 1NF, 2NF, 3NF prensipler uygulaması
- ✅ **ER Modelleme:** Entity-Relationship diyagram tasarımı
- ✅ **SQL Mastery:** Karmaşık JOIN, GROUP BY, agregasyon sorguları
- ✅ **Veri Temizleme:** ETL (Extract, Transform, Load) süreçleri
- ✅ **Python Entegrasyonu:** Pandas ile veritabanı hazırlığı

### Analitik Beceriler
- 📊 Büyük veri setlerinde pattern tanıma
- 📊 Demografik ve sosyo-ekonomik veri analizi
- 📊 İstatistiksel sorgu tasarımı

---

## 📁 Proje Dosya Yapısı

```
DB-Management-Sys-Term_Project/
├── 📄 README.md                    # Proje dokümantasyonu
├── 📄 ProjectSpecification.docx    # Proje gereksinimleri
├── 📄 db_project.mwb               # MySQL Workbench ER modeli
├── 📄 db_project.mwb.bak           # Model yedek dosyası
└── 📁 dblab_homework/
    ├── 📄 cleaned_dataset_FINAL.csv  # Temizlenmiş veri seti (16.7 MB)
    └── 📄 main_NEW.ipynb             # Veri işleme notebook'u
```

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
```bash
# Python kütüphaneleri
pip install pandas unidecode
```

### Veritabanı Kurulumu
```bash
# MySQL'de veritabanı oluşturma
mysql -u username -p database_name < schema.sql

# Veri yükleme (Python ile)
python load_data.py
```

### Jupyter Notebook Çalıştırma
```bash
cd dblab_homework
jupyter notebook main_NEW.ipynb
```

---

## 💡 Gelecek Geliştirmeler

- [ ] Web tabanlı dashboard entegrasyonu
- [ ] Machine Learning modelleri ile burs başarı tahmini
- [ ] REST API ile veritabanı erişimi
- [ ] Görselleştirme paneli (Power BI / Tableau)

---

## 📞 İletişik

Bu proje hakkında daha fazla bilgi almak veya işbirliği yapmak isterseniz benimle iletişime geçebilirsiniz.

---

*Bu proje, üniversite Veritabanı Yönetim Sistemleri dersi kapsamında geliştirilmiştir.*
