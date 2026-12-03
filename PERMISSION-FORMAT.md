
# Permission Format V1

## Tujuan
Menyimpan data hak akses pelanggan panel reseller.

## Data Pelanggan
- account_name: Nama akun hak akses.
- vps_ip: IP VPS pelanggan.
- expires_at: Tanggal kedaluwarsa YYYY-MM-DD.
- status: active atau revoked.
- rights: Hak akses pelanggan.

## Aturan
1. Satu nama akun hanya untuk satu IP VPS.
2. Satu IP VPS hanya untuk satu nama akun.
3. Nama akun didaftarkan oleh admin.
4. IP VPS didaftarkan oleh admin.
5. Masa aktif ditentukan oleh admin.
6. Pelanggan tidak dapat mengubah data permission.
7. Tanggal input admin menggunakan DD-MM-YYYY.
8. Sistem menyimpan tanggal menggunakan YYYY-MM-DD.

## Keamanan
- Data pelanggan hanya boleh dikelola admin.
- Data permission tidak boleh dapat diubah pelanggan.
- Validasi harus dilakukan sebelum instalasi.
- Kegagalan validasi tidak boleh menghentikan layanan VPS yang sudah berjalan.
- Data lama tidak boleh dihapus sebelum migrasi selesai dan diuji.
