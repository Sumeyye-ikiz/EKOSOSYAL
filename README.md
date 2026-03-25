# 🌿 EKOSOSYAL - İnteraktif Çevre ve Topluluk Platformu

EKOSOSYAL; kullanıcıların çevre ve iklim değişikliği hakkında bilgi edinmesini sağlayan ve doğayı korumak adına onları aktif eyleme geçmeye teşvik eden topluluk temelli, interaktif bir web platformudur. Proje, modern web teknolojilerini kullanarak güvenilir bilgi akışı sağlamayı ve kullanıcı etkileşimi ile toplumsal bir çevre bilinci oluşturmayı hedeflemektedir.

### 🎯 Sunulan Çözümler
* **Görev Kartları:** Teorik bilgiyi su tasarrufu ve atık yönetimi gibi uygulanabilir mikro adımlara bölerek pasif çevre bilincini eyleme dönüştürür.
* **Oyunlaştırma:** "Çevrecilik Puanı" ve rozet sistemi ile kullanıcı motivasyonunu artırır.
* **Gönderi Paylaşımı:** Çevre kirliliği, atık sorunları veya doğa dostu aktivitelerin görsel kanıtlarla birlikte topluluk akışında anlık olarak paylaşılmasını sağlar.
* **Topluluk Bilinci:** Vakıf ve kulüp etkinliklerinin tek bir platformdan duyurulmasını sağlayarak toplu katılımı teşvik eder.

### 💻 Benim Teknik Katkılarım (Backend & Systems Architect)
Bu projede **Backend Geliştirme** süreçlerinin yönetimini ve temel sistem mimarisinin kurulmasını üstlendim:
* **End-to-End API Tasarımı:** Uygulamanın en kritik veri akışı olan "Medya Destekli Bildirim" sisteminin tüm backend mantığını kurguladım ve API uç noktalarını (endpoints) geliştirdim.
* **Gelişmiş Veri & Medya Yönetimi:** `Multer` ara katman yazılımı ile asenkron dosya yükleme sistemini entegre ederek, görsellerin sunucu seviyesinde depolanması ve veritabanı yollarının hatasız işlenmesi süreçlerini yönettim.
* **Sistem Stabilitesi & Validasyon:** Yüksek boyutlu veri girişlerinde oluşabilecek performans kayıplarını optimize ettim ve backend tarafında hata toleransı yüksek doğrulama mekanizmaları (validation) kurdum.
* **Güvenlik Mimarisi:** Hassas verilerin ve veritabanı kimlik bilgilerinin güvenliğini sağlamak amacıyla güvenli yapılandırma protokollerini (`.env`) projeye dahil ettim.

### 👥 Proje Ekibi
Bu çalışma, Sivas Cumhuriyet Üniversitesi Bilgisayar Mühendisliği bünyesinde bir grup projesi olarak geliştirilmiştir:
* Rüveyda Yıldız (Frontend)
* Semiramis Yıldırım (Frontend)
* Rümeysa Doğan (Database Design)
* Hatice Kübra Ünal (Auth & User Management)
* **Sümeyye İkiz (Backend & Media Systems Architect)**
* Fatma Merve Kılıçarslan (Routing & Content Flow)
* Tuğba Ertengi (Community & Interaction API)

### 🛠 Kullanılan Teknolojiler
* **Backend:** Node.js, Express.js
* **Veritabanı:** MySQL (mysql2)
* **Frontend:** HTML5, CSS3, JavaScript (Vanilla JS)
* **Güvenlik & Araçlar:** Bcrypt, Dotenv, Multer, RESTful API

### 📦 Kurulum ve Çalıştırma
Projeyi yerel ortamınızda çalıştırmak için aşağıdaki adımları izleyin:
1. Bu depoyu klonlayın.
2. `npm install` komutu ile gerekli tüm bağımlılıkları yükleyin.
3. Projenin ana dizininde bir `.env` dosyası oluşturun ve veritabanı bağlantı bilgilerinizi girin.
4. `node server.js` komutu ile sunucuyu başlatın.
5. Tarayıcınızda `http://localhost:3000` adresine gidin.