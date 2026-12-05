# Acceptance Criteria

## Issue #15: Drag & Place Network Devices

### Kriteria Penerimaan:
1. **Device Selection**
   - User dapat membuka device menu dengan menekan tombol/key tertentu
   - Menu menampilkan minimal 4 jenis device: Router, Switch, PC, Server
   - Setiap device memiliki icon yang jelas dan deskripsi singkat

2. **Placement**
   - Setelah memilih device, cursor berubah menjadi mode placement
   - User dapat click di workspace untuk menempatkan device
   - Device muncul di posisi yang di-click dengan orientasi default
   - Device tidak bisa ditempatkan overlapping dengan device lain

3. **Visual Feedback**
   - Saat hover di valid position, tampilkan indicator hijau
   - Saat hover di invalid position (overlap), tampilkan indicator merah
   - Device yang sudah ditempatkan memiliki outline untuk selection

## Issue #13: Firewall and Wireless Configuration

### Kriteria Penerimaan:
1. **Firewall Rules**
   - User dapat membuka firewall configuration panel
   - Dapat menambah rule dengan format: source IP, dest IP, action (allow/deny)
   - Minimal dapat membuat 5 rules per device
   - Rules dapat di-edit dan delete

2. **Wireless Configuration**
   - Wireless router/AP dapat dikonfigurasi SSID
   - Dapat set security type (Open, WPA2)
   - Wireless device dapat scan available networks
   - Dapat connect ke wireless network dengan correct credentials

3. **Testing**
   - Firewall rules harus mempengaruhi hasil ping test
   - Blocked traffic harus gagal dalam ping test
   - Wireless connection harus terlihat secara visual (gelombang/icon)
