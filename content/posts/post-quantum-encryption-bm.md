---
title: "Amaran awam: Betulkah AI sudah memecahkan penyulitan internet? Apa makna penyulitan pasca-kuantum untuk kehidupan harian dan sistem anda"
slug: "post-quantum-encryption-bm"
date: "2026-12-03"
status: "Public"
type: "Post"
category: ["Advisory"]
tags: ["advisory", "security", "post-quantum", "encryption", "ai", "healthcare", "malaysia"]
summary: "Pada 2 Disember 2026, lapan syarikat teknologi dan AI utama menyokong panduan segera kerajaan AS untuk mempercepat peralihan kepada penyulitan pasca-kuantum. SHA-256 dan RSA-2048 tidak pecah semalaman. Ini apa yang sebenarnya berlaku, apa maknanya untuk kehidupan harian, dan langkah untuk orang awam serta pasukan IT."
thumbnail: null
---

<div style="text-align:center"><a href="/advisory/post-quantum-encryption-en">Read in English</a></div>

## Apa yang sebenarnya berlaku (dan apa yang tidak)

Kalau garis masa media sosial anda penuh dengan dakwaan bahawa AI baru sahaja memecahkan penyulitan internet, sistem bank, atau SHA-256 semalaman, tarik nafas dahulu. Ini fakta yang disahkan, dan ini khabar angin media sosial.

**1. Lapan syarikat teknologi dan AI utama mengeluarkan kenyataan bersama yang jarang berlaku (2 Disember 2026).**
Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI dan Oracle mengeluarkan kenyataan serentak menyokong panduan baharu kerajaan Amerika Syarikat:

> "Kami menyokong penuh panduan kerajaan AS yang menggesa organisasi beralih kepada algoritma dalam piawaian Kriptografi Pasca-Kuantum (PQC) Institut Piawaian dan Teknologi Kebangsaan (NIST) dan mempercepat peralihan ini secepat mungkin. Kami bekerjasama menyokong organisasi dan kerajaan melaksanakan perubahan ini di seluruh internet."

**2. Agensi keselamatan siber AS mengeluarkan amaran peralihan segera pada hari yang sama.**
Pejabat Pengarah Siber Kebangsaan AS (ONCD), Agensi Keselamatan Negara (NSA) dan CISA mengesahkan bahawa syarikat AI barisan hadapan telah mendedahkan secara bertanggungjawab penemuan matematik baharu yang memberi kesan kepada sebahagian kriptografi yang digunakan sekarang. Serentak dengan itu, NSA menerbitkan Amaran Keselamatan Siber **PP-26-4956** (*Immediate Actions to Push Toward Post-Quantum*).

Perkara paling penting, ONCD, NSA dan CISA menyatakan dengan jelas: **kemajuan AI terkini tidak membawa ancaman segera dan meluas kepada penyulitan yang digunakan hari ini.**

**3. Dari mana datangnya panik dan hantaran Elon Musk.**
Pada 29 November 2026, khabar angin tular di X mendakwa sebuah makmal AI telah memecahkan **RSA-2048**, iaitu piawaian penyulitan lama yang banyak digunakan untuk sijil laman web dan sistem lama. Elon Musk membalas, *"I've heard this from a few people,"* tanpa menamakan makmal atau menunjukkan bukti. Hantaran di media sosial kemudiannya mencampuradukkan RSA-2048, SHA-256 dan Bitcoin.

Kedudukan sebenar kriptografi hari ini:

- **SHA-256 tidak dipecahkan.** SHA-256 ialah fungsi pencincangan (hashing) untuk integriti data dan Bitcoin. Tiada AI yang menembusinya, dan komputer kuantum masa depan pun masih meninggalkannya selamat secara praktikal. (Musk sendiri kemudian mengulang siar penilaian yang menyatakan *"Your Bitcoin is safe (for now)."*)
- **RSA-2048 tidak terbukti dipecahkan.** Tiada makmal AI atau penyelidik yang menerbitkan kunci RSA-2048 yang berjaya difaktorkan atau serangan praktikal. Namun, RSA dan penyulitan lengkung eliptik (ECC) ialah kunci lama yang akan dapat dipecahkan oleh komputer kuantum pada masa depan, sebab itulah kerajaan dan syarikat teknologi mahu semua pihak mula beralih awal.
- **Apa yang sebenarnya diterbitkan oleh Anthropic (30 November 2026).** Anthropic menerbitkan empat kertas penyelidikan matematik teori (dibangunkan dengan model penyelidikan Claude yang belum dilancarkan dan disahkan dengan Lean 4) mengenai serangan kuantum terhadap kekisi berstruktur (structured lattices), iaitu asas matematik kepada piawaian pasca-kuantum NIST (ML-KEM dan ML-DSA). Panel bebas 21 pakar kriptografi (Cryptography Incident Review Group) dan Cloudflare kedua-duanya mengesahkan hasil itu **bersifat teori semata-mata**: ia "algoritma galaktik" yang memerlukan komputer kuantum yang belum wujud dengan berbilion qubit logik serta sumber pengkomputeran melebihi yang wujud di galaksi kita untuk menjejaskan sistem sebenar.

::: tab Orang awam

![Infografik amaran awam untuk orang awam: betulkah AI memecahkan penyulitan internet, cara kunci pasca-kuantum berfungsi, contoh kehidupan harian dan lima langkah sekarang](https://drmsr.dev/images/advisory/post-quantum-encryption-public-ms.png?v=1)

[Kongsi infografik orang awam](#share-image:/images/advisory/post-quantum-encryption-public-ms.png)

## Cara penyulitan pasca-kuantum berfungsi (dalam bahasa mudah)

Bayangkan penyulitan sebagai mangga kunci pada sampul surat yang anda hantar melalui internet.

**Mengapa kunci lama ada tarikh luput:**
Sebahagian besar internet dibina atas kunci lama (**RSA** dan **lengkung eliptik**). Ia bergantung pada satu jenis teka-teki matematik, seperti mendarab dua nombor perdana yang sangat besar. Komputer hari ini memerlukan ribuan tahun untuk membalikkannya. Masalahnya, ahli matematik sudah mengetahui jalan pintas (algoritma Shor) yang boleh digunakan oleh komputer kuantum masa depan untuk membuka kunci jenis itu dengan mudah, dan penyelidikan matematik berbantukan AI menjadikan tindakan menunggu lebih berisiko.

**Apa istimewanya kriptografi pasca-kuantum (PQC):**
Penyulitan pasca-kuantum bukan sekadar membesarkan mangga lama. Ia menukar kepada **jenis teka-teki matematik yang sama sekali berbeza**, seperti mencari titik terpendek tersembunyi di dalam grid berbilang dimensi yang sangat besar (dipanggil *kekisi* atau *lattice*). Komputer kuantum masa depan pun tidak mempunyai jalan pintas pantas untuknya.

**Mengapa menaik taraf hari ini menghalang "Kutip Sekarang, Nyahsulit Kemudian":**
Penyerang tidak perlu memecahkan data anda hari ini untuk memudaratkan anda kelak. Mereka boleh merakam trafik internet yang disulitkan hari ini, menyimpannya dalam cakera keras, dan menunggu bertahun-tahun sehingga komputer lebih canggih dapat membukanya.
- Jika data anda bergerak hari ini dengan **kunci lama**, salinan yang disimpan hari ini boleh dibuka pada masa depan.
- Jika data anda bergerak hari ini dengan **kunci pasca-kuantum**, salinan yang disimpan hari ini tetap terkunci pada masa depan.

Menukar mangga tahun hadapan tidak dapat mengunci semula surat yang sudah disalin semalam. Itulah sebabnya syarikat teknologi menggesa peralihan sekarang.

## Kalau 73% trafik Cloudflare sudah dinaik taraf, apa yang ada dalam baki ~27%?

Pada 1 Disember 2026, Cloudflare melaporkan bahawa **73% trafik web manusia** melalui rangkaiannya sudah dilindungi penyulitan pasca-kuantum. Ini merangkumi kebanyakan pelayaran moden apabila anda menggunakan pelayar Chrome, Safari atau Edge yang dikemas kini pada platform awan utama.

Baki **~27% (kira-kira seperempat hingga sepertiga trafik)** ialah bahagian internet yang lebih lama dan perlahan bertukar. Ia belum pecah hari ini, tetapi masih menggunakan kunci lama:

- **Telefon, pelayar dan aplikasi yang tidak dikemas kini.** Penyulitan pasca-kuantum hanya aktif apabila *kedua-dua* laman web dan peranti anda menyokongnya. Telefon lama atau pelayar yang berbulan-bulan tidak dikemas kini akan kembali menggunakan kunci lama.
- **Portal tempatan lama dan pelayan perniagaan kecil.** Banyak sistem klinik, laman web PKS, pelayan e-mel lama, VPN syarikat dan portal pembekal masih menjalankan perisian pelayan versi lama.
- **Perkakasan rumah dan pejabat.** Penghala Wi-Fi, kamera CCTV dan peranti pintar yang jarang menerima kemas kini perisian tegar (firmware).

## Bagaimana ini berkait dengan kehidupan harian anda

Tidak semua perkara yang anda buat dalam talian perlu kekal rahsia selama dua puluh tahun. Cara mudah menilai risiko diri sendiri ialah bertanya: **"Adakah saya masih peduli kalau orang baca perkara ini lima atau sepuluh tahun lagi?"**

- **Resit pasar raya anda 3 bulan lepas atau waranti peti sejuk:** Hampir sifar risiko sebenar. Tiada siapa sanggup membelanjakan kuasa superkomputer masa depan semata-mata mahu tahu barang dapur yang anda beli atau tarikh luput waranti peti sejuk anda.
- **Akaun bank anda:** Bank anda tidak digodam semalam, dan sesi log masuk tamat dalam beberapa minit. Bahagian yang penting untuk jangka panjang ialah **dokumen identiti dan kewangan jangka panjang** (salinan kad pengenalan, dokumen pinjaman, rekod cukai, penyata) serta memastikan aplikasi bank dan telefon anda sentiasa dikemas kini.
- **Perkara yang paling penting (rahsia jangka hayat panjang):** **Rekod perubatan dan keputusan makmal**, imbasan IC dan pasport, perjanjian undang-undang, mesej peribadi keluarga dan fail perniagaan. Kad kredit yang dicuri boleh dibatalkan dalam lima minit; diagnosis perubatan atau nombor kad pengenalan anda tidak boleh dibatalkan.

## Buat sekarang

1. **Kemas kini telefon, pelayar dan aplikasi anda hari ini.** Chrome, Safari, Firefox, iOS, Android, WhatsApp dan aplikasi bank mengaktifkan perlindungan pasca-kuantum secara automatik melalui kemas kini biasa. Mengemas kini peranti mengeluarkan anda daripada baki ~27% yang ketinggalan.
2. **Jangan panik memindahkan wang atau kripto kerana hantaran tular.** Bank dan SHA-256 tidak runtuh semalaman.
3. **Abaikan sebarang mesej yang menyuruh anda "naik taraf penyulitan" atau "sahkan semula akaun".** Penipu gemar menunggang tajuk berita sebegini. Tiada bank atau agensi kerajaan menghantar pautan untuk menaik taraf penyulitan; sentiasa buka aplikasi rasmi sendiri.
4. **Kekalkan pengesahan dua langkah dan kata laluan unik.** Pancingan data (phishing) dan kata laluan yang digunakan semula masih ribuan kali lebih berkemungkinan menggodam akaun anda hari ini berbanding matematik kuantum.
5. **Jika anda terperdaya dengan penipuan yang menunggang berita ini, hubungi 997 serta-merta.** Pusat Respons Scam Kebangsaan beroperasi 24 jam sehari.

:::

::: tab IT dan pembangun

![Infografik amaran awam untuk IT dan pembangun: peralihan penyulitan pasca-kuantum, enam langkah segera selari NSA PP-26-4956, dan panduan kesihatan](https://drmsr.dev/images/advisory/post-quantum-encryption-it-ms.png?v=1)

[Kongsi infografik IT](#share-image:/images/advisory/post-quantum-encryption-it-ms.png)

## Apa maknanya jika anda membangunkan atau mengendalikan sistem

Pengajaran daripada 2 Disember bukanlah "rombak seluruh sistem malam ini". Pengajarannya ialah **berhenti melayan peralihan pasca-kuantum sebagai masalah tahun 2035, dan bina ketangkasan kriptografi (crypto-agility) sekarang.**

Seperti yang disebut oleh Ketua Pegawai Eksekutif Cloudflare, Matthew Prince, minggu ini, anjakan sebenar bukan sekadar **"pasca-kuantum"** tetapi juga **"pasca-AI"**. Penyelidikan matematik berbantukan AI memendekkan garis masa. Walaupun satu kertas teori khusus tiada kesan praktikal hari ini, sistem yang mengekod keras (hardcode) RSA lama atau tidak dapat menukar algoritma penyulitan tanpa penulisan semula penuh sedang menanggung hutang teknikal yang serius.

Malaysia berada di hadapan di peringkat dasar: di bawah laporan *ASEAN Post-Quantum Cryptography Readiness 2026*, Malaysia diiktiraf sebagai satu-satunya negara ASEAN pada tahap kesiapsiagaan Tier 1, disokong oleh Dasar Kriptografi Negara (*MyKriptografi*) dan Akta Keselamatan Siber 2024 (Akta 854). Namun kesiapsiagaan dasar tidak menampal pelayan PKS, aplikasi klinik atau API tersuai secara automatik.

## Enam langkah praktikal (selari dengan NSA PP-26-4956)

1. **Senaraikan setiap tempat sistem anda menggunakan kriptografi.** Rekodkan semua penggunaan sijil TLS, kunci SSH, tandatangan API, JWT, penyulitan pangkalan data, VPN serta tandatangan perisian tegar atau kod. Anda tidak dapat memindahkan apa yang anda tidak pernah petakan.
2. **Kuatkuasakan TLS 1.3 dan aktifkan pertukaran kunci hibrid pasca-kuantum di pinggir rangkaian.** Jika laman atau API anda berada di belakang Cloudflare, AWS, Google Cloud atau binaan Nginx/OpenSSL moden, pastikan TLS 1.3 dengan pertukaran kunci hibrid PQC (seperti X25519MLKEM768) aktif, bukan jatuh kembali kepada tetapan lalai TLS 1.2 RSA lama.
3. **Berhenti mengekod keras algoritma kriptografi (bina ketangkasan kriptografi).** Pastikan suit sifer, kaedah pertukaran kunci dan algoritma tandatangan boleh dikonfigurasi melalui pustaka dan konfigurasi persekitaran. Elakkan mengunci pilihan RSA-1024/2048 lama secara tetap dalam logik aplikasi.
4. **Utamakan mengikut jangka hayat data ("Kutip Sekarang, Nyahsulit Kemudian").** Mulakan dengan sistem yang menghantar atau menyimpan data yang wajib kekal sulit 5 hingga 20 tahun dari sekarang: rekod perubatan, dokumen pengenalan diri, kontrak undang-undang dan sejarah kewangan.
5. **Semak pelan hala tuju pembekal serta akar kepercayaan perkakasan dan perisian tegar.** Perisian boleh ditampal dalam satu petang; perkakasan terbenam, peranti perubatan, penghala dan HSM selalunya tidak boleh. Minta pelan hala tuju NIST PQC (ML-KEM / ML-DSA / SLH-DSA) daripada pembekal sebelum memperbaharui atau membeli peralatan baharu.
6. **Asingkan dan pantau sistem lama yang belum boleh dinaik taraf.** Jika pelayan atau peranti lama tidak menyokong TLS 1.3 atau kemas kini PQC, jauhkan ia daripada internet awam, letakkan di belakang proksi TLS moden, dan log semua sambungan sifer lama supaya tiada yang terbiar.

## Jika anda dalam bidang kesihatan, baca dua kali

Rekod perubatan ialah sasaran paling jelas bagi serangan **Kutip Sekarang, Nyahsulit Kemudian**. Nombor kad kredit yang dicuri boleh dibatalkan dalam lima minit. Diagnosis pesakit, sejarah kesihatan mental, rekod genetik atau keputusan makmal yang berkait dengan nombor IC kekal sensitif sepanjang hayat.

Di bawah Akta Perlindungan Data Peribadi (PDPA) Malaysia, maklumat kesihatan ialah data peribadi sensitif, dan perkhidmatan kesihatan ialah salah satu daripada sebelas sektor kritikal di bawah Akta Keselamatan Siber 2024 (Akta 854). Jika anda mengendalikan sistem pengurusan klinik, aplikasi teleperubatan, portal makmal atau alat AI kesihatan, pastikan trafik antara klinik, awan dan pesakit menggunakan TLS 1.3 moden melalui penyedia pinggir yang menyokong PQC hari ini, dan jangan biarkan titik akhir tanpa penyulitan atau TLS lemah terdedah.

:::

## Rujukan

- Anthropic, 2 Disember 2026, [Joint statement on transition to post-quantum cryptography](https://www.anthropic.com/news/joint-statement-post-quantum-cryptography) (kenyataan bersama Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI dan Oracle)
- OpenAI, 2 Disember 2026, [Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography/)
- CISA, NSA & ONCD, 2 Disember 2026, [Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
- NSA, Disember 2026, [Cybersecurity Advisory PP-26-4956: Immediate Actions to Push Toward Post-Quantum (PDF)](https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF)
- Cloudflare Blog, 1 Disember 2026, [Post-quantum cryptography is still safe](https://blog.cloudflare.com/pq-is-still-safe/)
- The Star, 3 Disember 2026, [Anthropic, others support US post-quantum encryption guidance](https://www.thestar.com.my/tech/tech-news/2026/12/03/anthropic-others-support-us-post-quantum-encryption-guidance)
- The Edge Malaysia, [Liputan kebimbangan penyulitan AI](https://theedgemalaysia.com/node/828008)
