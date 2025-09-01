# Terraform Hello World Deployment

## Goal
Mendeploy EC2 instance dengan httpd server yang otomatis menampilkan halaman HTML "Hello World".

## Steps
1. Buat EC2 instance.
2. Buat security group yang membolehkan akses HTTP (port 80).
3. Gunakan user-data untuk install Apache dan pull kode dari Git.
4. Ekspektasi: EC2 berjalan dan bisa diakses via browser untuk menampilkan "Hello World".

