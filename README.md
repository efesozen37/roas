# roas
Router-on-a-stick and inter-VLAN routing exercise in Cisco Packet Tracer

# Router-on-a-Stick (ROAS) Lab

Cisco Packet Tracer üzerinde tek trunk bağlantısı (`Fa0/5`) üzerinden VLAN 10, 20, 30 ve 40'ı haberleştirdiğim, CLI doğrulaması ve "boz-bul" (troubleshooting) notlarını içeren ağ çalışması.

## Topoloji
- **Paket Tracer Dosyası:** `roas.pkt`
- **Router Subinterface'leri:** `.10.1`, `.20.1`, `.30.1`, `.40.1`
- **Switch Trunk:** `Fa0/5`

![Topoloji](topoloji-.png)

## VLAN ve IP Planı
| Cihaz | VLAN | Alt Ağ | Gateway |
| :--- | :--- | :--- | :--- |
| PC0 | 10 | `192.168.10.x/24` | `192.168.10.1` |
| PC1 | 20 | `192.168.20.x/24` | `192.168.20.1` |
| PC2 | 30 | `192.168.30.x/24` | `192.168.30.1` |
| PC3 | 40 | `192.168.40.x/24` | `192.168.40.1` |

## Doğrulama ve Yaşanan Hatalar
- İlk ping denemelerinde IP/gateway uyuşmazlıkları ve eski ağ adreslemeleri nedeniyle zaman aşımı/hatalar görüldü.
- Subinterface ve host ayarları eşitlendikten sonra VLAN'lar arası erişim doğrulandı.

### Ekran Görüntüleri
- Ping: `ping-screen.png`
- Host IP listeleri: `pc0-list.png`, `pc1-list.png`, `pc2-list.png`, `pc3-list.png`
- Router CLI: `router-cli.png`, `router-cli%20part2.png`, `router-cli%20part3.png`
- Switch CLI: `switch-cli.png`, `switch-cli%20part2.png`
