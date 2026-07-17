# Tugas Besar Mata Kuliah Artificial Intelligence pada Game

### Topik: Game Playing Agent menggunakan Algoritma Minimax dengan Alpha-Beta Pruning

**Dibuat oleh:**
- Vincent Emmanuel Suwardy / 6182201067
- Michael William Iswadi / 6182201019
- Lintang Kastara Erlangga / 6182201097

Proyek ini merupakan implementasi permainan **Gomoku (Five in a Row)** yang dilengkapi dengan agen kecerdasan buatan (AI) menggunakan algoritma **Minimax** dengan optimisasi **Alpha-Beta Pruning**. Pemain akan bertanding melawan AI pada papan berukuran **15 × 15**, dengan tujuan menyusun lima buah bidak secara berurutan, baik secara horizontal, vertikal, maupun diagonal.

## Fitur Utama

- **Game Playing Agent**: Menggunakan algoritma Minimax yang dipadukan dengan Alpha-Beta Pruning untuk menentukan langkah terbaik AI.
- **Tingkat Kesulitan**: Menyediakan beberapa tingkat kesulitan (Easy, Medium, dan Hard) yang membedakan kedalaman pencarian (search depth) AI.
- **Evaluasi Posisi**: AI menggunakan fungsi evaluasi untuk menilai kondisi papan dan memilih langkah yang paling menguntungkan.
- **Deteksi Kondisi Permainan**: Mendeteksi kemenangan, kekalahan, maupun hasil seri selama permainan berlangsung.
- **Antarmuka Interaktif**: Dibangun menggunakan **Cocos Creator** sehingga pemain dapat berinteraksi dengan permainan secara visual.

## Struktur Proyek

- **GameController**: Mengatur jalannya permainan, giliran pemain, validasi langkah, serta kondisi akhir permainan.
- **AIController**: Mengimplementasikan algoritma Minimax, Alpha-Beta Pruning, dan strategi pencarian langkah terbaik AI.
- **VisualController**: Mengatur tampilan papan permainan, bidak, dan animasi yang ditampilkan kepada pemain.
- **MainMenuController**: Mengatur tampilan menu utama dan pemilihan tingkat kesulitan permainan.
- **EndScreenController**: Menampilkan hasil permainan setelah pertandingan selesai.
- **GlobalVariables**: Menyimpan variabel global yang digunakan antar scene, seperti tingkat kesulitan dan warna bidak pemain.

## Cara Menjalankan

1. Pastikan **Cocos Creator 3.8.2** telah terinstal pada komputer.
2. Clone atau ekstrak proyek ini.
3. Buka folder proyek menggunakan **Cocos Creator**.
4. Jalankan proyek dengan menekan tombol **Preview** atau **Build** sesuai platform yang diinginkan.
5. Pilih tingkat kesulitan permainan, kemudian mulai bermain melawan AI.
