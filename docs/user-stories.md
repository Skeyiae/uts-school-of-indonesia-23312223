# User Stories

## Epic 1: Network Device Management

### US-01: Spawn Network Device
**Sebagai** siswa  
**Saya ingin** dapat memilih dan spawn device jaringan  
**Sehingga** saya dapat mulai membangun topologi jaringan

**Prioritas:** HIGH 🔴  
**Story Points:** 5

**Acceptance Criteria:**
- Tersedia menu untuk memilih jenis device (Router, Switch, PC, Server)
- Device muncul di workspace setelah dipilih
- Device dapat dilihat oleh player lain

### US-02: Configure IP Address
**Sebagai** siswa  
**Saya ingin** dapat mengatur IP address pada device  
**Sehingga** device dapat berkomunikasi dalam jaringan

**Prioritas:** HIGH 🔴  
**Story Points:** 8

**Acceptance Criteria:**
- Terdapat UI untuk input IP address
- System validasi format IP yang benar
- IP address tersimpan pada device

### US-03: Connect Devices
**Sebagai** siswa  
**Saya ingin** dapat menghubungkan dua device dengan kabel  
**Sehingga** dapat membentuk koneksi jaringan

**Prioritas:** MEDIUM 🟡  
**Story Points:** 5

**Acceptance Criteria:**
- Dapat memilih source dan destination device
- Visual cable muncul antara dua device
- Connection tersimpan dan replicated ke semua player

### US-04: Test Network Connectivity
**Sebagai** siswa  
**Saya ingin** dapat melakukan ping test  
**Sehingga** dapat memverifikasi apakah konfigurasi jaringan saya benar

**Acceptance Criteria:**
- Ada button/command untuk ping
- Menampilkan hasil ping (success/failed)
- Menampilkan statistik (latency, packet loss)

### US-05: Visualize Network Topology
**Sebagai** instruktur  
**Saya ingin** dapat melihat topology jaringan secara keseluruhan  
**Sehingga** dapat memahami desain yang dibuat siswa

**Acceptance Criteria:**
- Semua devices dan connections terlihat jelas
- Dapat zoom in/out untuk melihat detail
- Label IP address terlihat pada setiap device
