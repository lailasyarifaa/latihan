[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/2D-Dt7wx)
[![Open in Visual Studio Code](https://classroom.github.com/assets/open-in-vscode-2e0aaae1b6195c2367325f4f02e2d04e9abb55f0b24a779b69b11b9e10269abc.svg)](https://classroom.github.com/online_ide?assignment_repo_id=20940500&assignment_repo_type=AssignmentRepo)
# Tugas 1: Dasar GitHub & Python

Selamat datang di tugas pertama Anda! Tugas ini dirancang untuk membantu Anda memahami dasar penggunaan GitHub dan Python.

---

## 📋 Instruksi

1. **Clone repositori ini** ke komputer lokal Anda:
   ```bash
   git clone https://github.com/UMM-GURU/analisis-big-data-tugas-1b-{namauser}.git
   cd assignment1-namauser

2. Buka file notebook tugas1.ipynb menggunakan Jupyter Notebook atau Google Colab.

3. Selesaikan tugas berikut:
  - Jalankan semua cell sampai sebelum bagian cetak nama dan NIM, lalu buat commit
  - Cetak NIM dan nama lengkap Anda di cell yang disediakan, lalu buat commit.
  - Update cell latihan 1, lalu buat commit
  - Update cell latihan 2, lalu buat commit
  - Lakukan push ke remote repository

**Minimal ada 4 commit tambahan**, Anda bisa memiliki lebih dari itu.

Contoh melakukan commit dan push menggunakan terminal:

    ```
    git add tugas.ipynb
    git commit -m "Menyelesaikan tugas 1"
    git push
    ```

Bisa juga menggunakan interface di IDE seperti VS Code

Jika mengerjakan menggunakan VS Code (sangat disarankan, standard dunia kerja):
- Pastikan python sudah terinstall
- Instalasi dan setup GitHub di komputer lokal:
  - MAC: https://www.youtube.com/watch?v=p0Js7IF17yI
  - Windows 11: https://www.youtube.com/watch?v=AdzKzlp66sQ
- Instalasi VS Code: https://code.visualstudio.com/docs/setup/setup-overview
- Menggunakan Git dengan VS Code: https://www.youtube.com/watch?v=Vn0LYZ8Qepc
- Clone dan instalasi packages + menjalankan file tugas
   - Jalankan perintah clone seperti di atas
   - Masuk ke folder repositori
   - Buat virtual environment:
      ```
      python -m venv venv
      ```
      atau
      ```
      python3 -m venv venv
      ```
   - Aktivasi virtual environment:
      ```
      # Windows command prompt:
      venv\Scripts\activate

      # Windows Power Shell
      .\venv\Scripts\Activate.ps1

      # macOS / Linux
      source venv/bin/activate
      ```
   - Install Dependencies dari requirements.txt
     ```
     pip install -r requirements.txt
     ```
   - Daftarkan kernel
     ```
     python -m ipykernel install --user --name=venv --display-name "Python (venv-tugas1)"
     ```
     atau
     ```
     python3 -m ipykernel install --user --name=venv --display-name "Python (venv-tugas1)"
     ```
   - Buka file: `tugas1.ipynb`
   - Pilih kernel yang baru saja diftarkan: `Python Environments → Python (venv-tugas1)`

Mengapa menggunakan virtual environment?
- Memisahkan komponen antar proyek/tugas agar tidak konflik.
- Menjaga versi dependensi tetap konsisten.
- Melindungi instalasi Python utama dari perubahan.
- Memudahkan reproduksi dan kolaborasi proyek.
- Dapat dihapus tanpa memengaruhi sistem.

Jika menggunakan Google Colab:
- Setiap kali menyelesaikan tahapan pengerjaan tugas, lakukan `Save a copy to GitHub`
