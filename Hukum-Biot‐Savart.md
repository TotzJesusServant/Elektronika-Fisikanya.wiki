Vektor dl dan r bukan vektor satuan.


## Perbedaan dB dan B
Perbedaan antara \( dB \) dan \( B \) adalah sebagai berikut:

1. **\( dB \)**:
   - \( dB \) adalah diferensial atau perubahan kecil dalam medan magnetik \( B \).
   - Ini adalah kontribusi kecil dari medan magnetik yang dihasilkan oleh elemen panjang kawat.
   - \( dB \) adalah hasil dari hukum Biot-Savart yang menyatakan bahwa medan magnetik di suatu titik yang dihasilkan oleh elemen panjang \( dl \) yang membawa arus \( I \) adalah proporsional terhadap \( dl \) dan sinar sudut antara \( dl \) dan vektor jarak \( r \).

2. **\( B \)**:
   - \( B \) adalah medan magnetik total di suatu titik yang dihasilkan oleh kawat lurus panjang.
   - Ini adalah jumlah dari semua kontribusi \( dB \) dari semua elemen panjang kawat yang menyusun kawat tersebut.
   - \( B \) dapat dihitung dengan menjumlahkan atau mengintegrasikan semua kontribusi \( dB \) dari setiap elemen panjang kawat menggunakan hukum Biot-Savart.

Dengan demikian, perbedaan utama antara \( dB \) dan \( B \) adalah bahwa \( dB \) adalah kontribusi kecil dari medan magnetik yang dihasilkan oleh elemen panjang kawat, sedangkan \( B \) adalah medan magnetik total di suatu titik yang disebabkan oleh semua elemen panjang kawat.

Tentu, berikut adalah contoh soal sederhana yang melibatkan pengintegrasian \( dB \) untuk mencari \( B \):

## Contoh Soal:**
Sebuah kawat lurus panjang membawa arus sebesar 2 A. Jarak dari titik A ke kawat tersebut adalah 0.1 meter. Hitunglah medan magnetik di titik A yang disebabkan oleh kawat tersebut.

**Solusi:**
Kita akan menggunakan hukum Biot-Savart untuk menemukan medan magnetik di titik A yang dihasilkan oleh kawat tersebut. Diberikan bahwa jarak dari kawat ke titik A adalah 0.1 meter, mari kita ambil elemen panjang \( dl \) dari kawat sebagai variabel integrasi.

Hukum Biot-Savart menyatakan bahwa kontribusi elemen panjang \( dB \) ke medan magnetik di suatu titik adalah:

\[ dB = \frac{\mu_0}{4\pi} \frac{I \, dl \sin(\theta)}{r^2} \]

Di mana:
- \( dB \) adalah diferensial medan magnetik yang dihasilkan oleh elemen panjang \( dl \).
- \( \mu_0 \) adalah permeabilitas vakum.
- \( I \) adalah arus dalam kawat (2 A).
- \( dl \) adalah elemen panjang kawat.
- \( \theta \) adalah sudut antara vektor \( dl \) dan vektor jarak \( r \).
- \( r \) adalah jarak dari elemen panjang \( dl \) ke titik A.

Karena kawat lurus panjang, arah medan magnetik di sekitar kawat adalah sejajar dengan kawat itu sendiri, sehingga \( \theta = 90^\circ \) dan \( \sin(\theta) = 1 \). Oleh karena itu, kita bisa menyederhanakan persamaan menjadi:

\[ dB = \frac{\mu_0}{4\pi} \frac{I \, dl}{r^2} \]

Untuk menghitung medan magnetik total \( B \) di titik A, kita harus mengintegrasikan semua kontribusi \( dB \) dari semua elemen panjang kawat menggunakan hukum Biot-Savart. Dalam hal ini, elemen panjang \( dl \) dapat dianggap sebagai titik \( dl \) berada di sumbu kawat.

Namun, untuk contoh sederhana ini, kita akan menggunakan nilai konstan untuk elemen panjang kawat \( dl \), yaitu \( dl = dx \). Dengan demikian, kita memiliki:

\[ B = \int dB = \frac{\mu_0}{4\pi} \frac{I}{r^2} \int dx \]

Integrasi dari \( dx \) akan menghasilkan panjang total kawat, dalam hal ini kita anggap panjang kawat tersebut adalah \( L \). Oleh karena itu, kita dapat menyederhanakan persamaan menjadi:

\[ B = \frac{\mu_0}{4\pi} \frac{I}{r^2} \times L \]

Kemudian, kita bisa memasukkan nilai-nilai yang diberikan dan menyelesaikan perhitungannya. Semoga ini membantu!
