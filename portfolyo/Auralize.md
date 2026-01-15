# 🌟 Auralize - Yapay Zeka Destekli Yaratıcı Aura Keşif Platformu

---

## 📋 Proje Özeti

**Auralize**, kullanıcıların yaratıcı "auralarını" keşfetmelerine ve geliştirmelerine olanak tanıyan, yapay zeka destekli, interaktif bir full-stack web platformudur. Görsel quizler, kişisel tercihler ve serbest girdiler aracılığıyla yapay zeka destekli sanat eserleri, hikâyeler ve sesler üreterek herkesin içindeki yaratıcılığı ortaya çıkarmayı hedefler.

---

## 🎯 Proje Amacı ve Hedefler

| Hedef | Açıklama |
|-------|----------|
| **Kişisel Keşif** | Kullanıcıların yaratıcı eğilimlerini ve düşünce tarzlarını keşfetmelerini sağlamak |
| **Yapay Zeka Destekli İçgörüler** | Quiz cevaplarını analiz ederek kullanıcılara güçlü yönleri, potansiyelleri ve düşünme stilleri hakkında derinlemesine içgörüler sunmak |
| **Görsel ve Hikaye Deneyimi** | Kullanıcının aurasını görsel kristaller ve kişiselleştirilmiş hikayelerle temsil etmek |
| **Topluluk ve Paylaşım** | Kullanıcıların aura sonuçlarını paylaşabilecekleri ve başkalarının sonuçlarını görebilecekleri bir topluluk alanı oluşturmak |

---

## 🏗️ Sistem Mimarisi

```
┌─────────────────────────────────────────────────────────────────────┐
│                        Auralize Platform                            │
├─────────────────────────────────────────────────────────────────────┤
│                                                                     │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐      │
│  │   Frontend   │◄──►│   Backend    │◄──►│   AI Services    │      │
│  │   (React)    │    │  (Node.js)   │    │ (OpenAI/DeepSeek)│      │
│  └──────────────┘    └──────────────┘    └──────────────────┘      │
│         │                   │                     │                │
│         ▼                   ▼                     ▼                │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────────┐      │
│  │ Framer Motion│    │   Express    │    │   GPT-4o-mini    │      │
│  │ Animasyonlar │    │   REST API   │    │   Metin Üretimi  │      │
│  └──────────────┘    └──────────────┘    └──────────────────┘      │
│         │                   │                                      │
│         ▼                   ▼                                      │
│  ┌──────────────┐    ┌──────────────┐                              │
│  │ React Router │    │   Winston    │                              │
│  │  Navigasyon  │    │   Logging    │                              │
│  └──────────────┘    └──────────────┘                              │
│                                                                     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 💻 Kullanılan Teknolojiler

### Frontend Stack

| Teknoloji | Versiyon | Kullanım Alanı |
|-----------|----------|----------------|
| **React** | 19.1.0 | Kullanıcı arayüzü oluşturma |
| **TypeScript** | 4.9.5 | Tip güvenliği ve geliştirme deneyimi |
| **React Router DOM** | 7.5.0 | Sayfa yönlendirme ve navigasyon |
| **Framer Motion** | 12.6.3 | Gelişmiş animasyonlar ve geçişler |
| **Axios** | 1.8.4 | HTTP istemci ile API iletişimi |
| **React Icons** | 5.5.0 | İkon kütüphanesi |
| **UUID** | 11.1.0 | Benzersiz ID oluşturma |

### Backend Stack

| Teknoloji | Versiyon | Kullanım Alanı |
|-----------|----------|----------------|
| **Node.js** | - | Sunucu tarafı JavaScript çalışma ortamı |
| **Express** | 4.19.2 | Web uygulama framework'ü |
| **TypeScript** | 5.4.5 | Tip güvenliği |
| **OpenAI SDK** | 4.93.0 | OpenAI API entegrasyonu |
| **Winston** | 3.17.0 | Loglama ve hata yönetimi |
| **CORS** | 2.8.5 | Cross-Origin kaynak paylaşımı |
| **dotenv** | 16.5.0 | Ortam değişkenleri yönetimi |

### Yapay Zeka Servisleri

| Servis | Model | Kullanım Alanı |
|--------|-------|----------------|
| **OpenAI** | GPT-4o-mini | Kişiselleştirilmiş aura hikayeleri ve içgörüler |
| **DeepSeek** | DeepSeek AI | Alternatif AI servis sağlayıcı |
| **Stable Diffusion** | (Planlanan) | Görsel sanat eseri üretimi |
| **AudioLDM** | (Opsiyonel) | Aura temalı melodi üretimi |

---

## 📁 Proje Yapısı

```
auralize/
├── frontend/                      # React Frontend Uygulaması
│   ├── public/                    # Statik dosyalar
│   │   └── auralize_logo.jpg      # Proje logosu
│   ├── src/
│   │   ├── components/            # Yeniden kullanılabilir bileşenler
│   │   │   ├── common/            # Ortak bileşenler
│   │   │   ├── layout/            # Header, Footer
│   │   │   └── quiz/              # Quiz bileşenleri
│   │   ├── data/                  # Veri dosyaları
│   │   │   ├── quizzes/           # Quiz soruları (JSON)
│   │   │   │   ├── creativeQuiz.json
│   │   │   │   ├── careerQuiz.json
│   │   │   │   ├── moodQuiz.json
│   │   │   │   └── personalQuiz.json
│   │   │   └── prompts/           # AI prompt şablonları
│   │   ├── hooks/                 # Özel React Hook'ları
│   │   ├── pages/                 # Sayfa bileşenleri
│   │   │   ├── Home.tsx           # Ana sayfa
│   │   │   ├── QuizPage.tsx       # Quiz sayfası
│   │   │   ├── QuizSelection.tsx  # Quiz seçim sayfası
│   │   │   ├── Gallery.tsx        # Topluluk galerisi
│   │   │   ├── Profile.tsx        # Kullanıcı profili
│   │   │   ├── AuraGame.tsx       # Aura oyunu
│   │   │   └── results/           # Sonuç sayfaları
│   │   │       ├── CreativeResult.tsx
│   │   │       ├── CareerResult.tsx
│   │   │       ├── MoodResult.tsx
│   │   │       └── PersonalResult.tsx
│   │   ├── services/              # API servisleri
│   │   │   ├── openaiService.ts
│   │   │   ├── deepseekService.ts
│   │   │   └── auraDataService.ts
│   │   ├── styles/                # CSS dosyaları
│   │   ├── types/                 # TypeScript tip tanımları
│   │   ├── utils/                 # Yardımcı fonksiyonlar
│   │   ├── App.tsx                # Ana uygulama bileşeni
│   │   ├── routes.tsx             # Rota tanımları
│   │   └── index.tsx              # Giriş noktası
│   └── package.json
│
├── backend/                       # Node.js Backend API
│   ├── src/
│   │   ├── controllers/           # İstek işleyicileri
│   │   │   ├── auraController.ts
│   │   │   └── quizController.ts
│   │   ├── routes/                # API rotaları
│   │   │   ├── auraRoutes.ts
│   │   │   └── quizRoutes.ts
│   │   ├── services/              # İş mantığı servisleri
│   │   │   ├── aiService.ts       # AI servis yöneticisi
│   │   │   ├── openaiService.ts   # OpenAI entegrasyonu
│   │   │   ├── deepseekService.ts # DeepSeek entegrasyonu
│   │   │   ├── promptService.ts   # Prompt yönetimi
│   │   │   ├── userDataService.ts # Kullanıcı veri yönetimi
│   │   │   └── fileSystemService.ts
│   │   ├── types/                 # Tip tanımları
│   │   │   └── auraTypes.ts
│   │   ├── utils/                 # Yardımcı fonksiyonlar
│   │   │   ├── logger.ts
│   │   │   ├── cacheManager.ts
│   │   │   └── answerAnalyzer.ts
│   │   ├── data/                  # Prompt verileri
│   │   │   └── prompts.json
│   │   ├── app.ts                 # Express uygulama ayarları
│   │   └── server.ts              # Sunucu başlatma
│   └── package.json
│
├── docs/                          # Çoklu dil dokümantasyonu
│   ├── README_EN.md               # İngilizce
│   ├── README_ZH.md               # Çince
│   ├── README_FR.md               # Fransızca
│   ├── README_RU.md               # Rusça
│   ├── README_ES.md               # İspanyolca
│   ├── README_IT.md               # İtalyanca
│   ├── README_JP.md               # Japonca
│   ├── README_KR.md               # Korece
│   ├── README_AR.md               # Arapça
│   └── README_PT.md               # Portekizce
│
├── requirements.txt               # Python bağımlılıkları
└── README.md                      # Ana dokümantasyon
```

---

## ✨ Temel Özellikler

### 1. 🎮 Dinamik ve Etkileşimli Quiz Sistemi

Kullanıcılar çok adımlı, oyunlaştırılmış bir "Yaratıcı Keşif Yolculuğu" deneyimi yaşar:

- **4 Farklı Quiz Türü:**
  - Yaratıcı Aura Quiz'i (20 soru)
  - Kariyer Aura Quiz'i
  - Duygu Aura Quiz'i
  - Kişisel Gelişim Quiz'i

- **Zengin Soru Formatları:**
  - Görsel seçenekler (resimler, renkler)
  - Emoji tabanlı sorular
  - Şekil ve desen seçimleri
  - Metin tabanlı tercihler

### 2. 🌟 AI Destekli Aura Analizi

Yapay zeka, quiz cevaplarını analiz ederek kişiselleştirilmiş sonuçlar üretir:

- **Dinamik Aura Tipi Belirleme:** Cevap örüntülerine göre aura tipi otomatik hesaplanır
- **Kişiselleştirilmiş Hikaye:** GPT-4o-mini ile benzersiz aura hikayeleri
- **Derinlemesine İçgörüler:**
  - Güçlü yanlar analizi
  - Potansiyel alanları
  - Düşünme tarzı profili
  - Özel aura başlığı

### 3. 🎨 Aura Tipleri

| Aura Tipi | Emoji | Renk Paleti | Açıklama |
|-----------|-------|-------------|----------|
| Yaratıcı | ✨ | Mor-Pembe | Hayal gücü ve yenilik odaklı |
| Analitik | 🔍 | Mavi-Mor | Mantıklı düşünme ve problem çözme |
| Empatik | 💗 | Yeşil-Turkuaz | Duygusal zeka ve bağ kurma |
| Enerjik | ⚡ | Turuncu-Kırmızı | Dinamizm ve hareket |
| Vizyoner | 👁️ | Mavi-Cyan | Geleceği görme ve büyük düşünme |
| Liderlik | 👑 | Mor-Turuncu | İkna etme ve yönlendirme |
| Dengeli | ☯️ | Mavi Tonları | Uyum ve denge |
| Tutkulu | 🔥 | Kırmızı Tonları | Heyecan ve motivasyon |
| Huzurlu | 🌊 | Yeşil-Sarı | Sakinlik ve iç barış |
| Farkındalıklı | 🧠 | Mavi-Yeşil | Şu ana odaklanma |

### 4. 🎮 Aura Oyunu

Kristal toplama tabanlı interaktif bir mini oyun:

- **Zorluk Seviyeleri:** Kolay, Orta, Zor
- **Aura Tipi Bazlı Kristaller:** Her aura tipine özel kristal renkleri
- **Puan ve Rozet Sistemi:** Başarılar için ödüller
- **Parçacık Efektleri:** Canvas tabanlı dinamik arka plan

### 5. 🌐 Topluluk Galerisi

Kullanıcıların aura sonuçlarını paylaşabilecekleri sosyal alan:

- Aura paylaşımları
- Beğeni sistemi
- Hashtag desteği
- Kullanıcı profilleri

### 6. 📊 Kişisel Profil

- Geçmiş quiz sonuçları
- Oyun istatistikleri (yüksek skorlar)
- Kazanılan rozetler
- Aura evrimi takibi

---

## 🔧 Teknik Özellikler ve Mimari Kararlar

### Modüler Servis Mimarisi

Proje, farklı AI servisleri arasında sorunsuz geçiş yapabilecek şekilde tasarlanmıştır:

```typescript
// aiService.ts - AI Servis Yöneticisi
export const getCombinedAuraData = async (
  auraType: string,
  username: string,
  answers: { [key: number]: string },
  preferredService: string = 'openai'
): Promise<AuraServiceResponse> => {
  const serviceName = getAIService(preferredService);
  switch (serviceName) {
    case 'deepseek':
      return await deepseekService.getCombinedAuraData(auraType, username, answers);
    case 'openai':
      return await getCombinedAuraDataFromOpenAI(auraType, username, answers);
    default:
      // Varsayılan yanıt
  }
};
```

### Akıllı Önbellek Mekanizması

- API maliyetlerini azaltan cache sistemi
- 24 saatlik önbellek süresi
- Servis kesintilerinde yedek yanıt

### Hata İşleme ve Yedekleme

```typescript
try {
  return await primaryService.getCombinedAuraData(params);
} catch (error) {
  logger.warn(`${preferredService} servisi başarısız oldu, yedek servise geçiliyor`);
  return await backupService.getCombinedAuraData(params);
}
```

### Tip Güvenliği

TypeScript ile tam tip tanımları:

```typescript
// auraTypes.ts
export interface AuraServiceResponse {
  story: string;
  strengths: string;
  potential: string;
  thinkingStyle: string;
  auraTitle: string;
  source: 'openai' | 'deepseek' | 'llama' | 'default';
  fromCache?: boolean;
}

export interface AnswerSummary {
  answerCounts: { a: number; b: number; c: number; d: number };
  answerPattern: string;
  answerDetails: string;
  dominantTrait: string;
  secondaryTrait: string;
}
```

---

## 🎨 UI/UX Özellikleri

### Animasyonlar

- **Framer Motion** ile sayfa geçişleri
- **Canvas tabanlı** parçacık efektleri
- **3D Kristal** yükleme animasyonu
- **Gradient arka planlar** ile dinamik görsellik

### Responsive Tasarım

- Mobil uyumlu arayüz
- Esnek grid sistemi
- Touch-friendly etkileşimler

### Kullanıcı Deneyimi

- Kademeli içerik yükleme
- İlerleme göstergeleri
- Kristal yükleme animasyonları
- Smooth scroll efektleri

---

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler

- Node.js v16+
- npm veya yarn
- OpenAI API Anahtarı (veya DeepSeek API)

### Kurulum Adımları

```bash
# Depoyu klonlayın
git clone https://github.com/xPoleStarx/auralize.git
cd auralize

# Frontend bağımlılıklarını yükleyin
cd frontend
npm install

# Backend bağımlılıklarını yükleyin
cd ../backend
npm install

# Ortam değişkenlerini ayarlayın
cp .env.example .env
# OPENAI_API_KEY değerini ekleyin

# Backend'i başlatın
npm run dev

# Yeni terminal'de Frontend'i başlatın
cd ../frontend
npm start
```

### Ortam Değişkenleri

```env
OPENAI_API_KEY=your_openai_api_key
DEEPSEEK_API_KEY=your_deepseek_api_key (opsiyonel)
DEFAULT_AI_SERVICE=openai
PORT=3001
```

---

## 📈 Performans Optimizasyonları

| Optimizasyon | Açıklama |
|--------------|----------|
| **API Önbellekleme** | Tekrarlanan sorguları azaltmak için cache |
| **Lazy Loading** | Bileşenlerin gerektiğinde yüklenmesi |
| **Zaman Aşımı Yönetimi** | 3 dakikalık maksimum bekleme süresi |
| **Kademeli Yükleme** | Büyük içeriklerin parça parça yüklenmesi |
| **LocalStorage Kullanımı** | Kullanıcı verilerinin yerel depolanması |

---

## 🌍 Çoklu Dil Desteği

Proje 11 farklı dilde dokümantasyon içerir:

🇹🇷 Türkçe | 🇺🇸 English | 🇨🇳 中文 | 🇫🇷 Français | 🇷🇺 Русский | 🇪🇸 Español | 🇮🇹 Italiano | 🇯🇵 日本語 | 🇰🇷 한국어 | 🇸🇦 العربية | 🇧🇷 Português

---

## 🎯 Öğrenilen Beceriler ve Kazanımlar

### Teknik Beceriler

- ✅ **React 19** ile modern frontend geliştirme
- ✅ **TypeScript** ile tip güvenli programlama
- ✅ **Node.js/Express** ile RESTful API tasarımı
- ✅ **OpenAI API** entegrasyonu ve prompt mühendisliği
- ✅ **Framer Motion** ile gelişmiş animasyonlar
- ✅ **Canvas API** ile parçacık sistemleri
- ✅ **Modüler servis mimarisi** tasarımı

### Yazılım Mühendisliği Prensipleri

- ✅ **SOLID Prensipleri** uygulaması
- ✅ **Clean Code** yaklaşımı
- ✅ **Hata yönetimi** ve fallback stratejileri
- ✅ **Önbellekleme** stratejileri
- ✅ **API rate limiting** ve optimizasyon

### Soft Skills

- ✅ Full-stack proje yönetimi
- ✅ UX/UI tasarım prensipleri
- ✅ Çoklu dil dokümantasyon hazırlama

---

## 📊 Proje Metrikleri

| Metrik | Değer |
|--------|-------|
| **Toplam Dosya Sayısı** | ~100+ |
| **Frontend Sayfa Sayısı** | 10 |
| **Quiz Türleri** | 4 |
| **Desteklenen Diller** | 11 |
| **Aura Tipleri** | 10 |
| **Backend API Endpoint'leri** | ~10 |

---

## 🔗 Bağlantılar

- **GitHub:** [github.com/xPoleStarx/auralize](https://github.com/xPoleStarx/auralize)

---

## 📅 Proje Tarihi

**Geliştirme Dönemi:** 2024

---

## 🏷️ Etiketler

`React` `TypeScript` `Node.js` `Express` `OpenAI` `GPT-4` `Framer Motion` `Full-Stack` `AI` `Web Application` `Canvas API` `REST API`

---

*Bu proje, yapay zeka ve modern web teknolojilerini birleştirerek kullanıcılara benzersiz ve kişiselleştirilmiş bir deneyim sunmayı hedefleyen kapsamlı bir full-stack uygulamadır.*
