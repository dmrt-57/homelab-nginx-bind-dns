# Linux Web Server: Nginx + HTTPS + BIND9 DNS + Tailscale Split DNS

Homelab'ımdaki bir Ubuntu Server sanal makinesinde (Proxmox VE) **Nginx** ile bir web sitesi yayınladım. Siteye IP adresi yerine `isa.lab` alan adıyla ulaşılabilmesi için aynı sunucuya **BIND9** ile kendi DNS sunucumu kurdum. Son olarak istemci (MacBook) **Tailscale** kullandığı için, `isa.lab` sorgularını bu DNS sunucusuna yönlendiren bir **Split DNS** kuralı tanımladım.

> Eğitim programındaki "5. Linux Web Server Kurulumu" görevi kapsamında hazırlandı.

## Görev maddeleri

| # | Madde | Durum |
|---|---|---|
| 1 | Ubuntu Server kurulumu | ✅ Ubuntu Server 24.04 LTS (Proxmox VM) |
| 2 | SSH bağlantısı | ✅ |
| 3 | Kullanıcı ve yetki yönetimi | ✅ sudo yetkili kullanıcı |
| 4 | Nginx veya Apache kurulumu | ✅ Nginx 1.24 (Apache 8088 portuna taşındı) |
| 5 | Domain ve DNS yapılandırması | ✅ BIND9 ile `isa.lab` zone'u + Tailscale Split DNS |
| 6 | Web sitesi yayınlama | ✅ `https://isa.lab` |
| 7 | SSL / HTTPS | ✅ Kendi CA'm ile imzalı sertifika, HTTP → HTTPS yönlendirme |

## Mimari

```mermaid
flowchart LR
    Mac["MacBook Air<br/>(istemci)"] -- "isa.lab ?" --> TS["Tailscale MagicDNS<br/>100.100.100.100"]
    TS -- "Split DNS: isa.lab" --> BIND["BIND9<br/>192.168.10.115:53"]
    TS -- "diğer alan adları" --> NET["Normal DNS"]
    BIND -- "isa.lab dışı sorgular<br/>(forwarder)" --> MODEM["Modem DNS<br/>192.168.10.1"]
    Mac -- "HTTPS :443" --> NGINX["Nginx<br/>192.168.10.115:443"]
    NGINX --> SITE["/var/www/isa.lab/html"]
```

| Bileşen | Adres / Port | Not |
|---|---|---|
| Ubuntu Server VM | 192.168.10.115 | Proxmox VE üzerinde |
| Nginx | :443 ve :80 (IPv4 + IPv6) | `isa.lab` HTTPS ile yayında, 80 portu 443'e yönlendiriyor |
| Apache (Zabbix arayüzü) | :8088 | Port çakışması nedeniyle 80'den taşındı |
| BIND9 | :53 | `isa.lab` zone'u için yetkili, diğer sorguları modeme yönlendiriyor |
| Modem | 192.168.10.1 | Ağın varsayılan DNS'i |

## Kurulum adımları

### 1. Nginx kurulumu ve port çakışması

```bash
sudo apt update && sudo apt install nginx -y
sudo systemctl enable --now nginx
```

Nginx kuruldu ama başlamadı:

```
nginx: [emerg] bind() to 0.0.0.0:80 failed (98: Address already in use)
```

`ss` ile 80 portunu kimin kullandığını buldum:

```bash
sudo ss -tlnp
# *:80   users:(("apache2",...))   <- Zabbix arayüzü için kurulu Apache
```

Zabbix'i bozmamak için Apache'yi silmek yerine 8088 portuna taşıdım (önce `ss -tlnp` ile boş bir port seçtim):

```bash
sudo sed -i 's/^Listen 80$/Listen 8088/' /etc/apache2/ports.conf
sudo sed -i 's/<VirtualHost \*:80>/<VirtualHost *:8088>/' /etc/apache2/sites-enabled/*.conf
sudo apache2ctl configtest      # Syntax OK
sudo systemctl restart apache2 nginx
```

```
LISTEN 0 511  0.0.0.0:80   users:(("nginx",...))
LISTEN 0 511     [::]:80   users:(("nginx",...))
LISTEN 0 511       *:8088  users:(("apache2",...))
```

### 2. Web sitesi ve server block

```bash
sudo mkdir -p /var/www/isa.lab/html
sudo chown -R $USER:$USER /var/www/isa.lab/html
# site/index.html -> /var/www/isa.lab/html/index.html
# configs/nginx/isa.lab -> /etc/nginx/sites-available/isa.lab
sudo ln -sf /etc/nginx/sites-available/isa.lab /etc/nginx/sites-enabled/isa.lab
sudo nginx -t
sudo systemctl reload nginx
```

Config: [`configs/nginx/isa.lab`](configs/nginx/isa.lab)

### 3. BIND9 ile DNS sunucusu

Ağın DNS'i modem olduğu ve modeme özel kayıt eklenemediği için aynı sunucuya BIND9 kurdum:

```bash
sudo apt install bind9 bind9-dnsutils -y
# configs/bind/named.conf.local   -> /etc/bind/named.conf.local   (zone tanımı)
# configs/bind/db.isa.lab         -> /etc/bind/db.isa.lab         (A kayıtları)
# configs/bind/named.conf.options -> /etc/bind/named.conf.options (forwarder + erişim)
sudo named-checkconf
sudo named-checkzone isa.lab /etc/bind/db.isa.lab
sudo systemctl restart named && sudo systemctl enable named
sudo ufw allow 53
```

```
zone isa.lab/IN: loaded serial 2026121001
OK
```

- Zone dosyası: [`configs/bind/db.isa.lab`](configs/bind/db.isa.lab)
- `allow-query` / `allow-recursion` sadece yerel ağa açık (açık resolver olmasın diye).
- `isa.lab` dışındaki sorgular modeme (`forwarders`) gidiyor, böylece bu DNS'i kullanan cihazların interneti kesilmiyor.

### 4. Tailscale Split DNS

Mac'te Tailscale açık olduğu için DNS sorguları `100.100.100.100` (MagicDNS) üzerinden gidiyordu ve Wi-Fi'de tanımlanan DNS hiç kullanılmıyordu. Tailscale yönetim panelinde **DNS → Ad sunucusu ekle → Özel** ile `192.168.10.115` eklenip **Bölünmüş DNS (Split DNS)** açıldı ve alan adı `isa.lab` olarak kısıtlandı. Böylece sadece `isa.lab` sorguları BIND9'a gidiyor.

![Tailscale ad sunucusu ekleme](screenshots/tailscale-add-nameserver.png)

### 5. SSL / HTTPS

`isa.lab` sadece ev ağında çalıştığı için Let's Encrypt kullanılamıyor. Kendi sertifika otoritemi (CA) kurup sunucu sertifikasını onunla imzaladım, HTTP isteklerini HTTPS'e yönlendirdim ve CA'yı Mac'te güvenilir olarak tanıttım.

![nginx ayar testi](screenshots/ssl-2-nginx-test.png)

Bütün adımlar, testler ve geri dönüş yöntemi: [`docs/ssl-kurulum.md`](docs/ssl-kurulum.md)

## Doğrulama

Tarayıcıda `https://isa.lab`:

![isa.lab tarayıcıda](screenshots/ssl-3-tarayici.png)

Adres çubuğuna tıklayınca görünen tam adres:

![https adresi](screenshots/ssl-3b-adres-cubugu.png)

HTTP → HTTPS yönlendirmesi ve şifreli bağlantı testi:

![curl testi](screenshots/ssl-4-curl-test.png)

Aşağıdaki çıktılar HTTPS eklenmeden önceki DNS ve HTTP testlerine aittir.

**Sunucu üzerinde:**

```console
$ curl -s -4 -H "Host: isa.lab" http://localhost | head -3
<!DOCTYPE html>
<html lang="tr">
<head><meta charset="UTF-8"><title>İsa Demirtaş – Homelab</title></head>

$ dig @192.168.10.115 isa.lab +short
192.168.10.115
$ dig @192.168.10.115 www.isa.lab +short
192.168.10.115
$ dig @192.168.10.115 google.com +short     # forwarder çalışıyor
192.178.194.113
...
```

**İstemci (MacBook) üzerinde:**

```console
% nslookup isa.lab 192.168.10.115
Server:		192.168.10.115
Address:	192.168.10.115#53

Name:	isa.lab
Address: 192.168.10.115

% nslookup isa.lab          # Split DNS sonrası, Tailscale üzerinden
Server:		100.100.100.100
Address:	100.100.100.100#53

Name:	isa.lab
Address: 192.168.10.115

% curl http://isa.lab
<!DOCTYPE html>
<html lang="tr">
<head><meta charset="UTF-8"><title>İsa Demirtaş – Homelab</title></head>
<body>
  <h1>İsa Demirtaş</h1>
  <p>Bilişim Teknolojileri Teknisyeni – Ubuntu Server + Nginx</p>
</body>
</html>
```

## Karşılaşılan sorunlar ve çözümleri

| Sorun | Belirti | Sebep | Çözüm |
|---|---|---|---|
| Port çakışması | `bind() to 0.0.0.0:80 failed (98: Address already in use)` | Zabbix arayüzü için kurulu Apache 80'i tutuyordu | `ss -tlnp` ile tespit, Apache 8088'e taşındı |
| Config dosyası oluşmadı | `Command 'server' not found` | Server block bir dosyaya değil doğrudan terminale yapıştırıldı | `sudo tee ... <<'EOF'` ile dosyaya yazıldı |
| Yanlış site geliyor | `localhost` isteği Apache varsayılan sayfasını döndürüyor | `localhost` IPv6'ya (`::1`) çözülüyor, server block sadece IPv4 dinliyordu | `listen [::]:80;` eklendi |
| `isa.lab` çözülmüyor | `NXDOMAIN` | Ağın DNS'i modem, modeme özel kayıt eklenemiyor | Sunucuya BIND9 kuruldu |
| Mac yeni DNS'i kullanmıyor | `Server: 100.100.100.100` | Tailscale MagicDNS sorguları üstleniyor | Tailscale'de `isa.lab` için Split DNS |

## Dosya yapısı

```
.
├── README.md
├── configs/
│   ├── nginx/isa.lab              # Nginx server block
│   └── bind/
│       ├── named.conf.local       # zone tanımı
│       ├── named.conf.options     # forwarder ve erişim kuralları
│       └── db.isa.lab             # zone dosyası (A kayıtları)
├── docs/ssl-kurulum.md            # SSL / HTTPS kurulum notu
├── site/index.html                # yayınlanan sayfa
└── screenshots/
```

## Sonraki adımlar

- [ ] Nginx'i Zabbix için reverse proxy yapmak (`zabbix.isa.lab` → Apache :8088)
- [x] Internal CA ile HTTPS
- [ ] Zabbix'e Nginx ve BIND9 servis izleme eklemek

## İlgili projeler

- [homelab-proxmox-zabbix](https://github.com/dmrt-57/homelab-proxmox-zabbix): Aynı homelab'daki Proxmox + Zabbix izleme altyapısı
