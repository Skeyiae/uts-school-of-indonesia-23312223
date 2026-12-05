# Arsitektur Sistem

## Overview
School of Indonesia Network Simulator menggunakan arsitektur client-server berbasis Roblox dengan pemisahan logic antara server dan client.

## Komponen Utama

### 1. Server-Side Components

#### NetworkManager Service
- Mengelola state semua network devices
- Menyimpan konfigurasi IP address dan connections
- Memproses ping test dan packet simulation
- Broadcast changes ke semua clients

#### DeviceService
- Handle spawning dan deletion devices
- Validasi placement position
- Ownership management per device
- Replication ke clients

#### ConfigurationService
- Menyimpan dan validasi konfigurasi devices
- IP address validation
- Subnet calculation
- Firewall rules management

### 2. Client-Side Components

#### DeviceClient
- UI untuk device selection menu
- Drag & drop interaction
- Visual feedback untuk placement
- Local prediction untuk smooth UX

#### NetworkVisualization
- Rendering cables/connections
- Network topology display
- Packet animation
- IP label display

#### ConfigurationUI
- Interface untuk IP configuration
- Firewall rules editor
- Wireless settings panel
- Real-time validation feedback

### 3. Shared Components

#### Types Module
- Type definitions untuk Device, Connection, Configuration
- Enums untuk device types
- Interface contracts

#### RemoteEvents
- RequestSpawnDevice
- UpdateDeviceConfig
- CreateConnection
- RequestPingTest

## Data Flow

### Device Placement Flow
1. Client memilih device dari menu
2. Client request spawn ke Server via RemoteEvent
3. Server validates dan creates device
4. Server broadcast device spawn ke semua clients
5. All clients render device di posisi yang sama

### Configuration Flow
1. Client membuka config UI
2. Client input IP address
3. Client kirim config ke Server
4. Server validates format IP
5. Server saves config dan broadcast ke clients
6. Clients update local display

### Ping Test Flow
1. Client trigger ping command
2. Server receives ping request
3. Server checks network path
4. Server simulates packet transmission
5. Server calculates result (success/fail, latency)
6. Server sends result ke client
7. Client displays result di UI

## Security Considerations
- Semua game logic critical ada di server
- Client hanya handle UI dan visual
- Server validates semua input dari client
- Rate limiting untuk prevent spam requests
