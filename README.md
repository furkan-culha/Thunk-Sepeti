# 🍔 Yemek-Sepeti-Clone

**React, Vite, Redux ve Tailwind CSS** kullanılarak geliştirilmiş, Yemeksepeti'nden ilham alan örnek yemek sipariş uygulaması.

## 📌 Proje Hakkında

Yemek-Sepeti-Clone, kullanıcıların restoranları ve ürünleri görüntüleyebildiği, ürünleri sepetlerine ekleyip çıkarabildiği ve sipariş bilgilerini inceleyebildiği eğitim amaçlı bir web uygulamasıdır.

Proje; React ile bileşen tabanlı arayüz geliştirme, Redux ile global durum yönetimi ve json-server ile örnek API kullanımı konularını uygulamalı olarak ele almaktadır.

## 📸 Ekran Görüntüsü

![Yemek-Sepeti-Clone](./thunksepeti.gif)

## ✨ Öne Çıkan Özellikler

- **Restoran Listeleme:** Restoranları görüntüleme.
- **Ürün Listeleme:** Restoranlara ait ürünleri inceleme.
- **Sepet Yönetimi:** Ürünleri sepete ekleme ve sepetten çıkarma.
- **Sipariş Bilgileri:** Sipariş detaylarının görüntülendiği sayfa.
- **Global Durum Yönetimi:** Redux ile uygulama genelindeki verilerin yönetimi.
- **Örnek API:** json-server ile yerel sahte API kullanımı.
- **Modern Arayüz:** Tailwind CSS ile stillendirilmiş kullanıcı arayüzü.

## 🛠️ Kullanılan Teknolojiler

| Teknoloji | Kullanım Amacı |
|---|---|
| React | Bileşen tabanlı kullanıcı arayüzü |
| Vite | Geliştirme sunucusu ve derleme aracı |
| Redux | Global durum yönetimi |
| Tailwind CSS | Arayüz tasarımı ve stillendirme |
| json-server | Örnek REST API oluşturma |
| JavaScript | Uygulama mantığı |

## 🧱 Teknoloji Mimarisi

Proje, React'in bileşen tabanlı yapısı üzerine kurulmuştur.

- **Frontend:** React ile sayfa ve bileşen yönetimi.
- **State Management:** Redux ile sepet ve uygulama durumunun yönetimi.
- **API:** json-server üzerinden örnek verilerin sunulması.
- **Styling:** Tailwind CSS ile responsive arayüz geliştirme.
- **Build Tool:** Vite ile hızlı geliştirme ve üretim derlemesi.

## 🎨 Tasarım Yaklaşımı

Uygulama, yemek sipariş platformlarının temel kullanım akışını örnek alarak hazırlanmıştır.

- Restoran ve ürün odaklı içerik yapısı.
- Kolay anlaşılır sepet işlemleri.
- Sayfalar arasında düzenli kullanıcı akışı.
- Tailwind CSS ile esnek ve düzenlenebilir arayüz.

## 🚀 Kurulum ve Çalıştırma

Projeyi yerel ortamınızda çalıştırmak için aşağıdaki adımları izleyebilirsiniz.

**Gereksinimler:**
- Node.js
- npm

**1. Repoyu klonlayın:**

```bash
git clone https://github.com/furkan-culha/Yemek-Sepeti-Clone.git
```

**2. Proje klasörüne girin:**

```bash
cd Yemek-Sepeti-Clone
```

**3. Bağımlılıkları yükleyin:**

```bash
npm install
```

**4. Örnek API sunucusunu başlatın:**

```bash
npx json-server --watch db.json --port 5000
```

**5. Geliştirme sunucusunu başlatın:**

```bash
npm run dev
```

Uygulama, Vite tarafından belirtilen yerel adreste açılacaktır.

**Üretim derlemesi oluşturmak için:**

```bash
npm run build
npm run preview
```

## 📝 Geliştirme Notları

- `db.json` dosyası örnek verileri içerir ve json-server ile kullanılabilir.
- API sunucusu, uygulamanın kullandığı örnek verileri sağlamak için ayrı olarak çalıştırılmalıdır.
- Vite ve Tailwind CSS yapılandırmaları proje içerisinde bulunmaktadır.

## ⚖️ Lisans

Bu proje eğitim ve kişisel gelişim amacıyla hazırlanmıştır. Herhangi bir resmi Yemeksepeti uygulaması değildir.
