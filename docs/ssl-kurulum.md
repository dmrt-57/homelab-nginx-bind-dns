# Nginx'e HTTPS (SSL) ekleme: isa.lab

`http://isa.lab` sitesini şifreli `https://isa.lab` adresine taşıma notu.

`isa.lab` sadece ev ağımda çalışan bir alan adı olduğu için Let's Encrypt sertifika veremez (internetten doğrulayamaz). Bu yüzden kendi küçük sertifika otoritemi (CA) kurdum ve sunucu sertifikasını onunla imzaladım.

**Mantık:** CA = kimlik veren kurum, sunucu sertifikası = kimlik kartı. Mac, CA'ya güvenince onun imzaladığı sertifikaya da güvenir.

## 1. CA oluşturma

Ubuntu Server'da:

```bash
mkdir -p ~/ca && chmod 700 ~/ca && cd ~/ca
openssl genrsa -out ca.key 4096
chmod 600 ca.key
openssl req -x509 -new -key ca.key -sha256 -days 1825 -out ca.crt \
  -subj "/C=TR/O=Isa Homelab/CN=Isa Homelab CA" \
  -addext "keyUsage=critical,keyCertSign,cRLSign"
```

![CA oluşturma](../screenshots/ssl-0-ca.png)

## 2. Sunucu sertifikası

```bash
openssl genrsa -out isa.lab.key 2048
openssl req -new -key isa.lab.key -out isa.lab.csr -subj "/CN=isa.lab"

cat > isa.lab.ext <<'SON'
basicConstraints=CA:FALSE
keyUsage=digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:isa.lab,DNS:www.isa.lab
SON

openssl x509 -req -in isa.lab.csr -CA ca.crt -CAkey ca.key -CAcreateserial \
  -out isa.lab.crt -days 397 -sha256 -extfile isa.lab.ext
openssl verify -CAfile ca.crt isa.lab.crt
```

Beklenen son satır: `isa.lab.crt: OK`

![Sertifika doğrulama](../screenshots/ssl-1-verify.png)

## 3. Nginx ayarı

Önce yedek, sonra değişiklik:

```bash
sudo cp /etc/nginx/sites-available/isa.lab ~/isa.lab.yedek
sudo mkdir -p /etc/nginx/ssl
sudo cp isa.lab.crt isa.lab.key /etc/nginx/ssl/
sudo chmod 600 /etc/nginx/ssl/isa.lab.key

sudo tee /etc/nginx/sites-available/isa.lab > /dev/null <<'SON'
# HTTP -> HTTPS yönlendirme
server {
    listen 80;
    listen [::]:80;
    server_name isa.lab www.isa.lab;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    listen [::]:443 ssl;
    server_name isa.lab www.isa.lab;

    ssl_certificate     /etc/nginx/ssl/isa.lab.crt;
    ssl_certificate_key /etc/nginx/ssl/isa.lab.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    root /var/www/isa.lab/html;
    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
SON

sudo nginx -t && sudo systemctl reload nginx
sudo ufw allow 443/tcp
```

![nginx -t sonucu](../screenshots/ssl-2-nginx-test.png)

Sorun çıkarsa geri dönüş:

```bash
sudo cp ~/isa.lab.yedek /etc/nginx/sites-available/isa.lab
sudo nginx -t && sudo systemctl reload nginx
```

## 4. Sunucuda test

```bash
curl -sI --resolve isa.lab:80:127.0.0.1 http://isa.lab | head -5
curl --cacert ~/ca/ca.crt --resolve isa.lab:443:127.0.0.1 https://isa.lab
```

İlki `301 Moved Permanently`, ikincisi sayfanın HTML'ini döndürdü.

![curl testi](../screenshots/ssl-4-curl-test.png)

## 5. Mac'in CA'ya güvenmesi

Mac terminalinde (`KULLANICI`: Ubuntu kullanıcı adı):

```bash
scp KULLANICI@192.168.10.115:ca/ca.crt ~/Downloads/isa-homelab-ca.crt
sudo security add-trusted-cert -d -r trustRoot \
  -k /Library/Keychains/System.keychain ~/Downloads/isa-homelab-ca.crt
```

Kontrol: `curl -I https://isa.lab` sertifika uyarısı vermeden `200 OK` döndürdü.

![Mac'te güven ve test](../screenshots/ssl-5-mac-guven.png)

Tarayıcıda `https://isa.lab`:

![Tarayıcıda HTTPS](../screenshots/ssl-3-tarayici.png)

Adres çubuğuna tıklayınca görünen tam adres:

![https adresi](../screenshots/ssl-3b-adres-cubugu.png)

## Güvenlik notu

`ca.key` ve `isa.lab.key` özel anahtardır, **GitHub'a yüklenmez** ve kimseyle paylaşılmaz.
