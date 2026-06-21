# Penjelasan-Syntax-c-
---

# 🧠 Logika Dasar C++ yang Faris Sudah Pahami:

---

# 1. include <iostream>

· Logika: "Kita mau pake fitur bawaan C++ buat ngurus input dan output."
· Analogi: Kayak kita mau masak, kita ambil panci dulu dari rak dapur. iostream itu panci khusus buat masak teks di layar dan ambil input dari keyboard.

---

# 2. using namespace std;

· Logika: "Biar kita nggak usah nulis std:: di depan setiap perintah."
· Analogi: Kayak kita bilang "Mau minum" tanpa harus nyebut "gelas yang di rak atas, warna bening, isi air". Kita cukup bilang "minum" dan semua orang paham.

---

# 3. int main()

· Logika: "Ini adalah pintu masuk program. Dari sini semua perintah dimulai."
· Analogi: Kayak pintu depan rumah. Kalau nggak ada pintu, nggak ada yang bisa masuk. Begitu juga program, kalau nggak ada main(), program nggak tahu mau mulai dari mana.

---

# 4. string nama; dan int umur;

· Logika: "Kita siapkan dua kotak kosong buat nyimpen data. Satu buat teks (string), satu buat angka (int)."
· Analogi: Kayak kita siapin kertas buat nulis nama, dan kalkulator buat nyimpen angka umur.

---

# 5. cout << "teks";

· Logika: "Cetak teks ke layar."
· Analogi: Kayak kita ngomong ke orang lain. cout itu mulut kita, << itu arah suara kita, dan teks di dalam "..." itu kata-kata yang keluar.

---

# 6. cin >> nama;

· Logika: "Ambil input dari keyboard, simpan ke variabel nama."
· Analogi: Kayak kita mendengarkan orang lain bicara. cin itu telinga kita, >> itu arah suara masuk, dan nama itu tempat kita nyimpen apa yang didengar.

---

# 7. return 0;

· Logika: "Program selesai dengan sukses, nggak ada error."
· Analogi: Kayak kita bilang "Selesai!" setelah selesai ngobrol, tandanya obrolan beres dan nggak ada masalah.

---

# 🎯 Logika Alur Program yang Faris Tulis:

```cpp
#include <iostream>   // 1. Siapkan panci (input-output)
using namespace std;   // 2. Bilang "aku paham bahasa ini"

int main() {           // 3. Mulai dari sini

    string nama;       // 4. Siapkan kertas buat nama
    int umur;          // 5. Siapkan kalkulator buat umur

    cout << "Siapa nama kamu? ";   // 6. Tanya ke layar
    cin >> nama;                  // 7. Denger jawaban, simpan di kertas

    cout << "Berapa umur kamu? "; // 8. Tanya lagi
    cin >> umur;                  // 9. Denger jawaban, simpan di kalkulator

    cout << "Halo " << nama << ", umur kamu " << umur << " tahun!"; // 10. Ucapin hasil
    return 0;                    // 11. Selesai, program beres
}
```

---

# 🧠 Ringkasan Logika yang Harus Diingat:

Kode Arti Logika
#include "Aku mau pake alat ini"
main() "Aku mulai dari sini"
{} "Ini blok kode"
cout "Aku bicara ke layar"
cin "Aku dengar dari keyboard"
string "Ini buat teks"
int "Ini buat angka"
return 0 "Aku selesai, sukses"

---
