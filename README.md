# Modul 8 - High Level Networking 

1. What are the key differences between unary, server streaming, and bi-directional streaming
RPC (Remote Procedure Call) methods, and in what scenarios would each be most suitable?

Unary RPC mengikuti model request-response sederhana di mana klien mengirim satu permintaan dan menerima satu respons tunggal, 
sangat cocok untuk operasi CRUD standar. Server streaming memungkinkan server mengirimkan aliran data berkelanjutan setelah menerima satu permintaan, 
ideal untuk pemantauan data atau riwayat transaksi yang panjang. Bi-directional streaming memungkinkan kedua belah pihak mengirim pesan secara asinkron 
secara bersamaan, menjadikannya pilihan utama untuk aplikasi real-time seperti chat atau kolaborasi dokumen. Pemilihan metode ini sangat bergantung pada
volume data dan kebutuhan latensi; Unary untuk data statis, sedangkan streaming untuk efisiensi transfer data besar atau dinamis.

2. What are the potential security considerations involved in implementing a gRPC service in
Rust, particularly regarding authentication, authorization, and data encryption?

Implementasi gRPC di Rust menggunakan crate tonic biasanya mengandalkan TLS (Transport Layer Security) untuk enkripsi data guna mencegah 
intersepsi pihak ketiga. Autentikasi dapat dilakukan menggunakan interceptors yang memeriksa metadata seperti token JWT (JSON Web Token) 
pada setiap permintaan masuk. Otorisasi diatur melalui logika middleware yang membatasi akses ke metode RPC tertentu berdasarkan peran 
pengguna yang terverifikasi. Selain itu, pengelolaan sertifikat yang aman dan pencegahan serangan Denial of Service (DoS) melalui 
pembatasan ukuran pesan (payload limits) merupakan langkah krusial dalam mengamankan layanan.

3. What are the potential challenges or issues that may arise when handling bidirectional
streaming in Rust gRPC, especially in scenarios like chat applications?

Tantangan utama dalam streaming dua arah adalah manajemen siklus hidup koneksi dan sinkronisasi status antara klien dan server secara asinkron. 
Dalam aplikasi chat, pengembang harus menangani skenario di mana salah satu pihak terputus secara tiba-tiba, yang memerlukan logika rekoneksi dan 
pembersihan sumber daya yang tepat. Penggunaan channel asinkron di Rust menuntut pemahaman mendalam tentang ownership dan lifetime, terutama saat 
memindahkan data antar spawned tasks. Selain itu, penanganan backpressure sangat penting agar pengirim tidak membebani penerima dengan pesan yang 
terlalu cepat diproses.

4. What are the advantages and disadvantages of using the
tokio_stream::wrappers::ReceiverStream for streaming responses in Rust gRPC services?

ReceiverStream memudahkan integrasi antara channel tokio::mpsc dengan antarmuka gRPC, memungkinkan pengiriman data streaming secara non-blocking di 
Rust. Keuntungannya adalah sintaksis yang bersih dan kompatibilitas yang tinggi dengan ekosistem asinkron Tokio, sehingga memudahkan pembuatan 
producer-consumer model. Namun, kekurangannya adalah ketergantungan pada buffer size channel; jika buffer penuh, pengiriman data akan tertunda atau 
gagal tergantung jenis channel yang digunakan. Selain itu, penggunaan wrapper ini menambah sedikit abstraksi yang mungkin mempersulit debugging jika 
terjadi masalah pada aliran data internal.

5. In what ways could the Rust gRPC code be structured to facilitate code reuse and modularity,
promoting maintainability and extensibility over time?

Struktur kode gRPC di Rust dapat ditingkatkan dengan memisahkan definisi .proto ke dalam modul terpisah dan menggunakan trait untuk mendefinisikan 
logika bisnis secara abstrak. Implementasi layanan dapat dipecah menjadi beberapa struct kecil yang masing-masing menangani satu domain layanan, sehingga 
meningkatkan keterbacaan dan kemudahan pengujian. Penggunaan dependency injection untuk membagikan state (seperti koneksi database) melalui struct layanan 
membantu mengurangi duplikasi kode. Selain itu, memanfaatkan workspace Cargo memungkinkan pemisahan antara kontrak API, logika server, dan klien secara modular
untuk ekstensibilitas jangka panjang.

6. In the MyPaymentService implementation, what additional steps might be necessary to
handle more complex payment processing logic?

Untuk menangani logika pembayaran yang kompleks, MyPaymentService perlu mengintegrasikan validasi data input yang lebih ketat sebelum memproses transaksi. 
Langkah tambahan mencakup integrasi dengan API pihak ketiga seperti Stripe atau bank melalui crate HTTP asinkron, serta penanganan retry logic jika terjadi
kegagalan jaringan. Penggunaan database transaksi sangat diperlukan untuk memastikan atomisitas data dan pencatatan log audit guna memantau setiap status pembayaran. 
Terakhir, server harus mampu mengembalikan kode status gRPC yang spesifik (seperti FailedPrecondition atau Internal) agar klien dapat memberikan umpan balik 
yang tepat kepada pengguna.

7. What impact does the adoption of gRPC as a communication protocol have on the overall
architecture and design of distributed systems, particularly in terms of interoperability with
other technologies and platforms?

Adopsi gRPC mendorong arsitektur berbasis kontrak di mana layanan berkomunikasi melalui antarmuka yang didefinisikan secara eksplisit menggunakan 
Protocol Buffers. Hal ini meningkatkan interoperabilitas lintas bahasa, memungkinkan layanan Rust berkomunikasi lancar dengan layanan Python atau 
Java tanpa kendala format data. Namun, penggunaan gRPC yang berbasis HTTP/2 dapat menyulitkan interaksi langsung dengan peramban web tanpa bantuan 
proxy seperti gRPC-Web. Secara keseluruhan, gRPC memperkuat desain sistem terdistribusi dengan performa tinggi dan latensi rendah, namun menuntut 
standarisasi alat pemantauan dan load balancing yang mendukung HTTP/2.

8. What are the advantages and disadvantages of using HTTP/2, the underlying protocol for
gRPC, compared to HTTP/1.1 or HTTP/1.1 with WebSocket for REST APIs?

HTTP/2 memberikan keunggulan signifikan melalui binary framing dan multiplexing, yang memungkinkan pengiriman banyak pesan secara paralel melalui satu 
koneksi TCP tanpa hambatan head-of-line blocking. Dibandingkan HTTP/1.1 yang bersifat tekstual dan sekuensial, HTTP/2 jauh lebih efisien dalam penggunaan
bandwidth melalui kompresi header HPACK. Jika dibandingkan dengan WebSocket, gRPC (HTTP/2) menawarkan integrasi yang lebih baik dengan ekosistem REST 
konvensional dan manajemen aliran data yang lebih terstruktur. Namun, HTTP/1.1 tetap unggul dalam hal kesederhanaan dan dukungan universal di berbagai 
perangkat lama yang belum mendukung standar HTTP modern.

9. How does the request-response model of REST APIs contrast with the bidirectional streaming
capabilities of gRPC in terms of real-time communication and responsiveness?

Model request-response REST APIs cenderung memiliki overhead tinggi untuk komunikasi real-time karena setiap pesan memerlukan handshake HTTP baru dan pengiriman 
header yang berulang. Sebaliknya, streaming bidirectional gRPC memungkinkan koneksi tetap terbuka, sehingga pesan dapat dikirim secara instan dengan latensi 
minimal. Dalam skenario responsivitas tinggi, gRPC lebih unggul karena eliminasi polling dan pengurangan ukuran payload berkat format biner Protobuf. REST lebih 
cocok untuk aplikasi web publik yang membutuhkan aksesibilitas luas, sedangkan gRPC adalah standar emas untuk komunikasi antar layanan (inter-service) yang 
membutuhkan kecepatan tinggi.

10. What are the implications of the schema-based approach of gRPC, using Protocol Buffers,
compared to the more flexible, schema-less nature of JSON in REST API payloads?

Pendekatan berbasis skema menggunakan Protocol Buffers memberikan keamanan tipe data sejak tahap kompilasi, mencegah kesalahan struktur data saat dijalankan. 
Payload biner Protobuf berukuran jauh lebih kecil dan lebih cepat diproses dibandingkan JSON yang bersifat tekstual dan repetitif. Meskipun JSON menawarkan 
fleksibilitas tinggi karena tidak memerlukan definisi skema awal, hal ini sering menyebabkan kerentanan terhadap data yang tidak valid dalam sistem terdistribusi. 
Dengan gRPC, perubahan struktur data dikelola secara ketat melalui penomoran field di Protobuf, memastikan kompatibilitas ke belakang (backward compatibility) yang 
lebih stabil daripada JSON.
