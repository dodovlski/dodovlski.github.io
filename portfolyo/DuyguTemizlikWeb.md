# 🧹 Duygu Temizlik Web Uygulaması

## 📋 Proje Özeti

**Duygu Temizlik**, profesyonel temizlik hizmetleri sunan bir şirket için geliştirilmiş **full-stack web uygulamasıdır**. Proje; müşterilerin online hizmet talebinde bulunabildiği kullanıcı arayüzü, admin paneli ve RESTful API backend'den oluşan kapsamlı bir çözüm sunmaktadır.

| Bilgi | Detay |
|-------|-------|
| **Proje Türü** | Full-Stack Web Uygulaması |
| **Rol** | Full-Stack Developer |
| **Geliştirme Süresi** | 2025 |
| **Durum** | Tamamlandı ✅ |

---

## 🎯 Proje Hedefleri

1. **Müşteri Deneyimi**: Kullanıcıların kolay ve hızlı bir şekilde temizlik hizmeti talebinde bulunabilmeleri
2. **Çoklu Hizmet Desteği**: 28+ farklı temizlik hizmeti kategorisi için dinamik form yapısı
3. **Admin Yönetimi**: İşletme sahiplerinin talepleri ve iletişim mesajlarını yönetebilmesi
4. **Responsive Tasarım**: Mobil ve masaüstü cihazlarda sorunsuz çalışma

---

## 🛠️ Teknoloji Stack'i

### Frontend (Müşteri Arayüzü)
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **React 18** | UI bileşenleri ve state yönetimi |
| **Vite** | Hızlı geliştirme ortamı ve build |
| **React Router DOM 7** | Sayfa yönlendirme |
| **React Bootstrap** | UI component library |
| **Framer Motion** | Animasyonlar |
| **i18next** | Çoklu dil desteği altyapısı |
| **React Helmet Async** | SEO optimizasyonu |
| **Axios** | HTTP istekleri |
| **SASS** | Gelişmiş CSS yazımı |
| **AOS (Animate on Scroll)** | Scroll animasyonları |

### Admin Panel
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **React 19** | Modern React özellikleri |
| **Vite** | Build tool |
| **jwt-decode** | Token çözümleme |
| **React Router DOM 7** | Yönlendirme |
| **React Icons** | İkon kütüphanesi |

### Backend
| Teknoloji | Kullanım Amacı |
|-----------|----------------|
| **Node.js** | Runtime environment |
| **Express.js** | Web framework |
| **MongoDB** | NoSQL veritabanı |
| **Mongoose** | ODM (Object Document Mapper) |
| **JWT** | Authentication token |
| **bcryptjs** | Şifre hashleme |
| **CORS** | Cross-Origin Resource Sharing |
| **dotenv** | Environment variables |

---

## 📂 Proje Mimarisi

```
Duygu-Temizlik-Web/
│
├── 🎨 duygu-temizlik/          # Frontend (Müşteri Arayüzü)
│   ├── src/
│   │   ├── components/         # Yeniden kullanılabilir bileşenler
│   │   │   ├── Header.jsx
│   │   │   ├── Navbar.jsx
│   │   │   ├── Footer.jsx
│   │   │   ├── ServiceForm.jsx # Dinamik hizmet formu
│   │   │   ├── Layout.jsx
│   │   │   └── LoadingSpinner.jsx
│   │   │
│   │   ├── pages/              # Sayfa bileşenleri
│   │   │   ├── Home.jsx        # Ana sayfa
│   │   │   ├── AllServices.jsx # Tüm hizmetler
│   │   │   ├── About.jsx       # Hakkımızda
│   │   │   └── Contact.jsx     # İletişim
│   │   │
│   │   ├── context/            # React Context API
│   │   │   └── SearchContext.jsx
│   │   │
│   │   ├── data/               # Statik veriler
│   │   │   ├── formQuestions.json  # 28+ hizmet için sorular
│   │   │   └── addressData.json    # İl/İlçe/Mahalle verileri
│   │   │
│   │   ├── styles/             # CSS dosyaları
│   │   │   ├── global.css
│   │   │   ├── Home.css
│   │   │   ├── ServiceForm.css
│   │   │   └── ...
│   │   │
│   │   └── images/             # Hizmet görselleri
│   │
│   └── package.json
│
├── 🔧 admin-panel/             # Admin Paneli
│   ├── src/
│   │   ├── components/
│   │   │   ├── Layout.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   │
│   │   ├── pages/
│   │   │   ├── Dashboard.jsx   # İstatistik paneli
│   │   │   ├── Login.jsx       # Admin girişi
│   │   │   ├── Contacts.jsx    # İletişim mesajları
│   │   │   └── ServiceResponses.jsx
│   │   │
│   │   └── styles/
│   │
│   └── package.json
│
└── ⚙️ backend/                 # API Server
    ├── server.js               # Express app entry
    │
    ├── models/                 # MongoDB şemaları
    │   ├── Contact.js
    │   ├── ServiceRequest.js
    │   └── ServiceResponse.js
    │
    ├── routes/                 # API endpoint'leri
    │   ├── adminRoutes.js
    │   ├── contactRoutes.js
    │   ├── serviceRequestRoutes.js
    │   └── serviceResponseRoutes.js
    │
    ├── controllers/            # İş mantığı
    │   ├── adminController.js
    │   ├── contactController.js
    │   ├── serviceRequestController.js
    │   └── serviceResponseController.js
    │
    └── middlewares/
        └── auth.js             # JWT authentication
```

---

## ✨ Öne Çıkan Özellikler

### 🏠 Müşteri Arayüzü

#### 1. Dinamik Hizmet Formu Sistemi
- **28+ farklı hizmet kategorisi** için özelleştirilmiş soru setleri
- Koşullu sorular (seçime göre ek sorular)
- Adım adım (wizard) form deneyimi
- Progress bar ile ilerleme gösterimi
- Form önizleme ve onay mekanizması

```javascript
// Desteklenen Hizmetler
- Ev Temizliği
- Ofis Temizliği
- Koltuk / Halı Yıkama
- Apartman Temizliği
- İnşaat Sonrası Temizlik
- Dış Cephe Cam Temizliği
- Böcek İlaçlama
- ve 21 hizmet daha...
```

#### 2. Akıllı Adres Sistemi
- İl → İlçe → Mahalle hiyerarşik seçimi
- Türkiye geneli adres veritabanı
- Dinamik alan yükleme

#### 3. Modern UI/UX
- Carousel slider ile etkileyici ana sayfa
- Intersection Observer ile scroll animasyonları
- Responsive tasarım (mobil uyumlu)
- WhatsApp entegrasyonu

#### 4. SEO Optimizasyonu
- React Helmet ile dinamik meta tags
- Semantik HTML yapısı

---

### 🔐 Admin Paneli

#### Dashboard
- Toplam form yanıtı sayısı
- İletişim mesajları istatistiği
- Gerçek zamanlı veri güncellemesi

#### Özellikler
- JWT tabanlı güvenli giriş
- Korumalı route yapısı (ProtectedRoute)
- Hizmet taleplerini görüntüleme ve durum güncelleme
- İletişim mesajlarını yönetme

---

### ⚙️ Backend API

#### RESTful Endpoint'ler

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| POST | `/api/service-responses/:serviceId` | Yeni hizmet talebi |
| GET | `/api/service-responses/user` | Kullanıcı talepleri |
| GET | `/api/admin/service-responses` | Tüm talepler (Admin) |
| GET | `/api/admin/service-responses/stats` | İstatistikler |
| PATCH | `/api/admin/service-responses/:id/status` | Durum güncelle |
| GET | `/api/admin/contacts` | İletişim mesajları |
| POST | `/api/contacts` | İletişim formu |

#### Veritabanı Modelleri

**ServiceResponse (Hizmet Talebi)**
```javascript
{
  service_id: String,      // Hizmet türü ID
  service_name: String,    // Hizmet adı
  responses: Map,          // Dinamik form yanıtları
  status: Enum,            // beklemede | onaylandı | reddedildi | tamamlandı
  firstName: String,
  lastName: String,
  email: String,
  phone: String,
  address: String,
  date: Date,
  time: String,
  timestamps: true
}
```

**Contact (İletişim)**
```javascript
{
  firstName: String,
  lastName: String,
  email: String,
  phone: String,
  subject: String,
  message: String,
  timestamps: true
}
```

---

## 🎨 UI/UX Özellikleri

### Animasyonlar
- **Framer Motion**: Sayfa geçişleri ve micro-interactions
- **AOS**: Scroll-triggered animasyonlar
- **CSS Transitions**: Hover efektleri ve state değişimleri

### Görsel Tasarım
- Modern ve profesyonel renk paleti
- Gradient overlay'ler
- Card-based layout
- İkon entegrasyonu (React Icons, SVG)

### Responsive Breakpoints
- Mobil öncelikli tasarım
- Bootstrap grid sistemi
- Özel CSS media queries

---

## 🔒 Güvenlik Önlemleri

1. **JWT Authentication**: Admin panel erişim kontrolü
2. **bcryptjs**: Şifre hashleme
3. **CORS Configuration**: Güvenli cross-origin istekleri
4. **Input Validation**: Form alanı doğrulamaları
5. **Protected Routes**: Frontend ve backend koruma

---

## 📊 Teknik Özellikler

### Performance Optimizasyonları
- **Lazy Loading**: React.lazy() ile component splitting
- **Suspense**: Loading fallback
- **Vite**: Hızlı HMR ve optimized build
- **Image Optimization**: Dinamik görsel import

### State Yönetimi
- React Context API (SearchContext)
- Local state hooks (useState, useEffect)
- Form state management

---

## 🚀 Kurulum ve Çalıştırma

```bash
# Backend
cd backend
npm install
npm run dev          # Port: 5000

# Frontend
cd duygu-temizlik
npm install
npm run dev          # Port: 5173

# Admin Panel
cd admin-panel
npm install
npm run dev          # Port: 5174
```

### Environment Variables
```env
# Backend (.env)
MONGODB_URI=mongodb://...
PORT=5000
JWT_SECRET=your_secret_key
```

---

## 📸 Ekran Görüntüleri

> *Portfolyo sunumunda ekran görüntüleri eklenecektir.*

- Ana Sayfa (Hero Section + Carousel)
- Hizmetler Listesi
- Dinamik Form Wizard
- Admin Dashboard
- İletişim Sayfası

---

## 🎓 Öğrenilen Teknolojiler ve Deneyimler

1. **Full-Stack Geliştirme**: Frontend-Backend entegrasyonu
2. **RESTful API Tasarımı**: CRUD operasyonları
3. **MongoDB & Mongoose**: NoSQL veritabanı yönetimi
4. **JWT Authentication**: Token-based kimlik doğrulama
5. **React Best Practices**: Hooks, Context, Lazy Loading
6. **Responsive Design**: Mobile-first yaklaşım
7. **Form Management**: Kompleks dinamik form yapıları

---

## 📝 Sonuç

Duygu Temizlik Web Projesi, gerçek dünya iş gereksinimlerini karşılayan kapsamlı bir full-stack uygulamadır. Proje, temizlik sektöründeki bir işletmenin dijital dönüşümüne katkı sağlamak amacıyla geliştirilmiş olup, kullanıcı deneyimi odaklı tasarımı ve modüler mimarisi ile öne çıkmaktadır.

---

## 🔗 Bağlantılar

| Platform | Link |
|----------|------|
| **GitHub** | *[Repository linkiniz]* |
| **Live Demo** | *[Deploy edildiğinde]* |

---

*Bu proje, freelance çalışma kapsamında gerçek bir müşteri için geliştirilmiştir.*
