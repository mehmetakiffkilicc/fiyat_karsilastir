# Fiyat Karşılaştır

Türkiye'deki marketlerin (ŞOK, Migros, A101, BİM, Tarım Kredi vb.) ürün fiyatlarını otomatik olarak çeken, karşılaştıran ve takip eden modern bir web uygulaması.

## Özellikler

- **Otomatik Veri Çekme**: Puppeteer ile market sitelerinden gerçek zamanlı fiyat bilgisi toplama
- **Fiyat Karşılaştırma**: Aynı ürünleri farklı marketlerde karşılaştırma
- **Akıllı Ürün Eşleştirme**: Farklı marketlerdeki aynı ürünleri otomatik tespit etme (muadil matcher)
- **Fiyat Geçmişi**: Ürün bazlı fiyat değişimlerini takip etme ve grafiklerle görüntüleme
- **Barkod Desteği**: Barkod numarası ile ürün arama ve karşılaştırma
- **Besin Değerleri**: Ürün besin bilgilerini görüntüleme
- **Mobil Uyumlu**: Tüm cihazlarda sorunsuz çalışan responsive tasarım
- **Sepet Yönetimi**: Ürünleri sepete ekleyip marketler arası toplam fiyat karşılaştırması

## Teknolojiler

| Katman | Teknoloji |
|--------|-----------|
| Frontend | TypeScript, Vite, Chart.js |
| Backend | Node.js, Express |
| Veritabanı | SQLite |
| Web Scraping | Puppeteer, Cheerio |

## Proje Yapısı

```
fiyat-karsilastir/
├── src/                    # Frontend kaynak kodları (TypeScript)
│   ├── main.ts             # Ana uygulama girişi
│   ├── cart.js             # Sepet işlevselliği
│   ├── product-detail.js   # Ürün detay sayfası
│   └── style.css           # Global stiller
├── server/                 # Backend API ve scraper
│   ├── index.js            # Express API sunucusu
│   ├── db.js               # Veritabanı bağlantısı
│   ├── run-scrape.js       # Scraping çalıştırıcı
│   ├── master-orchestrator.js  # Scraping orkestratörü
│   ├── muadil_matcher.js   # Ürün eşleştirici
│   ├── unit_converter.js   # Birim dönüştürücü
│   ├── scrapers/           # Market bazlı scraper modülleri
│   └── utils.js            # Yardımcı fonksiyonlar
├── public/                 # Statik dosyalar
├── baslat.bat              # Uygulamayı başlatma scripti
└── guncelle.bat            # Veri güncelleme (scraping) scripti
```

## Kurulum

### Gereksinimler

- Node.js (v18 veya üzeri)
- npm

### Adımlar

1. **Repo'yu klonlayın:**
   ```bash
   git clone https://github.com/mehmetakiffkilicc/fiyat_karsilastir.git
   cd fiyat_karsilastir
   ```

2. **Frontend bağımlılıklarını yükleyin:**
   ```bash
   npm install
   ```

3. **Backend bağımlılıklarını yükleyin:**
   ```bash
   cd server
   npm install
   cd ..
   ```

## Kullanım

### Geliştirme Modu

Uygulamayı başlatmak için `baslat.bat` dosyasını çift tıklayın veya manuel olarak:

```bash
# Backend'i başlatın (yeni terminal)
cd server
node index.js

# Frontend'i başlatın (yeni terminal)
npm run dev
```

- **Backend API**: http://localhost:3001
- **Frontend**: http://localhost:5173

### Veri Güncelleme

Marketlerden güncel fiyatları çekmek için `guncelle.bat` dosyasını çalıştırın:

```bash
cd server
node run-scrape.js
```

> **Not:** Scraping işlemi Puppeteer kullandığı için birkaç dakika sürebilir ve bir tarayıcı penceresi açacaktır.

## API Endpoints

| Method | Endpoint | Açıklama |
|--------|----------|----------|
| GET | `/api/products` | Ürünleri listele |
| GET | `/api/products/:id` | Ürün detayı |
| GET | `/api/search?q=...` | Ürün arama |
| GET | `/api/barcode/:barcode` | Barkod ile ürün sorgula |
| GET | `/api/markets` | Market listesi |
| GET | `/api/prices` | Fiyat listesi |

## Lisans

MIT

## Katkıda Bulunma

1. Bu repo'yu fork edin
2. Feature branch oluşturun (`git checkout -b feature/yeni-ozellik`)
3. Değişikliklerinizi commit edin (`git commit -m 'Yeni özellik eklendi'`)
4. Branch'inizi push edin (`git push origin feature/yeni-ozellik`)
5. Pull Request açın
