Aplikasi Printing untuk VercelIni adalah aplikasi Point of Sale (POS) sederhana untuk usaha printing yang dirancang untuk di-deploy di Vercel.Struktur ProyekPastikan struktur file dan folder Anda terlihat seperti ini:/
|-- public/
|   |-- vite.svg
|-- src/
|   |-- App.jsx         (Kode utama aplikasi Anda)
|   |-- index.css     (Kode Tailwind CSS)
|   |-- index.jsx       (Entry point React)
|-- .gitignore
|-- index.html
|-- package.json
|-- README.md
|-- vercel.json
Langkah-langkah Deployment1. Persiapan LokalBuat Folder Proyek: Buat folder baru di komputer Anda untuk proyek ini.Buat File: Salin dan tempel konten dari setiap dokumen yang saya berikan ke dalam file yang sesuai di dalam folder proyek Anda.Install Dependencies: Buka terminal di folder proyek Anda dan jalankan perintah berikut:npm install
2. Konfigurasi Environment Variables di VercelSebelum Anda mengunggah ke GitHub, Anda perlu menyiapkan Environment Variables di Vercel. Ini adalah cara aman untuk menyimpan informasi sensitif seperti kunci API Firebase Anda.Login ke Vercel: Buka vercel.com dan login.Buat Proyek Baru: Klik "Add New... -> Project".Hubungkan Repositori GitHub: Hubungkan akun GitHub Anda dan pilih repositori yang akan Anda buat untuk aplikasi ini.Konfigurasi Proyek:Framework Preset: Vercel seharusnya secara otomatis mendeteksi Vite. Jika tidak, pilih Vite.Build and Output Settings: Biarkan pengaturan default.Environment Variables: Ini adalah bagian terpenting. Tambahkan variabel berikut:VITE_APP_ID: Masukkan ID aplikasi unik Anda (misalnya: printing-jaya-abadi).VITE_INITIAL_AUTH_TOKEN: Masukkan token otentikasi Firebase Anda jika ada. Jika tidak, biarkan kosong.VITE_FIREBASE_CONFIG: Salin seluruh objek konfigurasi Firebase Anda (mulai dari { hingga }) dan tempel di sini. Pastikan ini dalam satu baris tanpa jeda baris.3. Unggah ke GitHubBuat Repositori Baru: Buka GitHub dan buat repositori baru (bisa public atau private).Inisialisasi Git: Di terminal dalam folder proyek Anda, jalankan perintah berikut:git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/NAMA-REPOSITORI.git
git push -u origin main
(Ganti USERNAME dan NAMA-REPOSITORI dengan milik Anda).4. Deploy di VercelSetelah Anda mendorong kode ke GitHub, Vercel akan secara otomatis memulai proses build dan deployment. Anda dapat melihat progresnya di dashboard Vercel Anda.Setelah selesai, Vercel akan memberikan Anda URL publik untuk aplikasi Anda.