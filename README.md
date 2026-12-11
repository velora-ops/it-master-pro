# 🚀 IT Master Pro — Kişisel 3D IT Akademi & Helpdesk Simülatörü

[🇹🇷 Türkçe](#-türkçe-kurulum-ve-kullanım-rehberi) | [🇬🇧 English](#-english-installation--usage-guide)

---

## 🇹🇷 Türkçe Kurulum ve Kullanım Rehberi

**IT Master Pro**; bilgisayar donanımı, ağ teknolojileri, Windows Server / Active Directory yönetimi ve saha destek süreçlerini **3D etkileşimli laboratuvarlar ve canlı simülasyonlarla** sıfırdan öğreten kapsamlı bir eğitim platformudur.

### ✨ Öne Çıkan Özellikler
* **3D Donanım Laboratuvarı:** Anakart, işlemci, RAM, GPU, M.2 SSD ve PSU bileşenlerini 360° inceleme, patlatma görünümü (Exploded View) ve arıza teşhis görevleri.
* **3D Ağ Kabini & Canlı CMD Terminali:** Fiber modem, router, switch ve NVR cihazlarını inceleme; `ping`, `ipconfig`, `tracert`, `nslookup` komutlarıyla gerçek ağ arızalarını çözme.
* **Sistem & Server Simülatörü:** VMware sanal makine kurulumu, Windows 11 yapılandırması ve Windows Server Active Directory kullanıcı/yetki yönetimi.
* **19 Modüllük Kapsamlı Müfredat & Mülakat Simülatörü:** Saha IT süreçleri, otomasyon betikleri, teknik mülakat soruları ve kişisel IT destek asistanı.

### 💻 Bilgisayara Nasıl İndirilir ve Kurulur?

#### Yöntem 1: Git Kullanarak Kurulum (Önerilen)
Bilgisayarınızda **Node.js** ve **Git** yüklüyse terminali (CMD veya PowerShell) açıp aşağıdaki komutları sırasıyla çalıştırın:

1. **Projeyi bilgisayarınıza çekin (Clone):**
   ```bash
   git clone https://github.com
   ```
2. **Proje klasörüne girin:**
   ```bash
   cd it-master-pro
   ```
3. **Gerekli paketleri yükleyin:**
   ```bash
   npm install
   ```
4. **Uygulamayı başlatın:**
   ```bash
   npm run dev
   ```
   *(Terminalde beliren `http://localhost:5173` bağlantısına tıklayarak uygulamayı tarayıcınızda açabilirsiniz.)*

#### Yöntem 2: ZIP Olarak İndirme (Git Olmadan)
1. Sağ üstteki yeşil **`<> Code`** butonuna tıklayın ve **Download ZIP** seçeneğini seçin.
2. İnen ZIP dosyasını bir klasöre çıkartın.
3. Klasörün içinde terminali açıp `npm install` ve ardından `npm run dev` komutlarını çalıştırın.

---

## 🇬🇧 English Installation & Usage Guide

**IT Master Pro** is an interactive **3D IT Academy & Helpdesk Simulator** designed to teach computer hardware, networking, Windows Server / Active Directory administration, and real-world IT support troubleshooting from scratch.

### ✨ Key Features
* **3D PC Hardware Lab:** Interactive 360° motherboard, CPU, RAM, GPU, NVMe SSD, and PSU inspection with Exploded View and hands-on repair missions.
* **3D Network Rack & Live CLI Terminal:** Interactive enterprise rack (Modem, Router, 24-Port Switch, NVR) paired with a working Command Prompt (`ping`, `ipconfig`, `tracert`, `nslookup`) for network troubleshooting.
* **System & Server Simulator:** Step-by-step VMware Workstation, Windows 11 setup, and Windows Server Active Directory user/permission labs.
* **19-Module IT Curriculum & Interview Simulator:** Comprehensive field guides, automation scripts, technical interview prep, and an integrated IT Support Assistant.

### 💻 How to Clone & Run on PC

#### Method 1: Using Git (Recommended)
Make sure **Node.js** and **Git** are installed on your system, then open your terminal and run:

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   ```
2. **Navigate into the project directory:**
   ```bash
   cd it-master-pro
   ```
3. **Install dependencies:**
   ```bash
   npm install
   ```
4. **Start the local development server:**
   ```bash
   npm run dev
   ```
   *(Open the displayed `http://localhost:5173` URL in your browser to launch the app.)*

#### Method 2: Download as ZIP
1. Click the green **`<> Code`** button at the top right and select **Download ZIP**.
2. Extract the archive to a folder on your PC.
3. Open a terminal inside that folder and run `npm install` followed by `npm run dev`.
