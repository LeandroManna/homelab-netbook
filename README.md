# homelab-netbook

Servidor casero de laboratorio montado sobre una netbook vieja con procesador Intel Atom. Sin monitor, sin escritorio, 100% por SSH.

---

## Hardware

| Componente | Detalle |
|---|---|
| Modelo | Gateway LT25 |
| CPU | Intel Atom N450 @ 1.66GHz |
| RAM | 2GB DDR2 667MHz |
| Disco | HDD 320GB SATA |
| Red | WiFi Centrino N1000 + Ethernet AR8152 |

---

## Sistema operativo

**Debian 12 Bookworm** — instalación mínima sin escritorio (solo SSH server + utilidades estándar).

Kernel: `6.1.0-44-686-pae` (i386, correcto para el Atom N450)

RAM idle tras instalación: ~107MB de 1.95GB disponibles.

---

## Instalación paso a paso

### 1. Descargar la ISO correcta

El Atom N450 es de 32 bits, por lo que se necesita la ISO **i386**:

```
https://cdimage.debian.org/cdimage/archive/12.0.0/i386/iso-cd/
```

Archivo: `debian-12.0.0-i386-netinst.iso`

Grabar en pendrive con Rufus o Balena Etcher.

---

### 2. Instalación de Debian

Durante el instalador:

- **Particionado:** Guiado — utilizar todo el disco → Todos los ficheros en una partición
- **Mirror:** `debian.unnoba.edu.ar` (Argentina) o el más cercano a tu región
- **Selección de programas:** desmarcar todo excepto:
  - ☑ SSH server
  - ☑ Utilidades estándar del sistema
- **GRUB:** instalar en la unidad principal (`/dev/sda`)

---

### 3. Primer arranque y configuración

Conectarse por SSH:

```bash
ssh tuusuario@192.168.x.x   # reemplazar con la IP real del servidor
```

Evitar suspensión al cerrar la tapa, editar `/etc/systemd/logind.conf`:

```ini
HandlePowerKey=ignore
HandleSuspendKey=ignore
HandleHibernateKey=ignore
HandleLidSwitch=ignore
HandleLidSwitchExternalPower=ignore
HandleLidSwitchDocked=ignore
IdleAction=ignore
```

Aplicar:

```bash
sudo systemctl restart systemd-logind
```

Actualizar el sistema:

```bash
sudo apt update && sudo apt upgrade -y
```

Instalar utilidades básicas:

```bash
sudo apt install sudo curl git wget nano htop -y
```

Agregar el usuario a sudo:

```bash
sudo usermod -aG sudo tuusuario
```

Crear swap de 2GB (importante con poca RAM):

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

---

### 4. Tailscale — acceso remoto desde cualquier lugar

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

Abrir la URL que aparece en pantalla, iniciar sesión con la cuenta de Tailscale e instalar Tailscale también en el dispositivo desde el que se quiere conectar.

IP de ejemplo asignada por Tailscale: `100.x.x.x`

---

### 5. Nginx

```bash
sudo apt install nginx -y
sudo systemctl enable --now nginx
```

Verificar en el navegador: `http://192.168.x.x` (reemplazar con la IP local del servidor)

---

### 6. Flask + Gunicorn

Instalar dependencias:

```bash
sudo apt install python3 python3-pip python3-venv -y
```

Crear el entorno y el proyecto:

```bash
mkdir -p ~/proyectos/miapp
cd ~/proyectos
python3 -m venv venv
source venv/bin/activate
pip install flask gunicorn
```

Crear `~/proyectos/miapp/app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.route('/')
def index():
    return '<h1>Home Lab funcionando!</h1>'

if __name__ == '__main__':
    app.run()
```

---

### 7. Servicio systemd para Flask

Crear `/etc/systemd/system/miapp.service`:

```ini
[Unit]
Description=Mi app Flask
After=network.target

[Service]
User=tuusuario
WorkingDirectory=/home/tuusuario/proyectos/miapp
Environment="PATH=/home/tuusuario/proyectos/venv/bin"
ExecStart=/home/tuusuario/proyectos/venv/bin/gunicorn --bind 127.0.0.1:5000 app:app
Restart=always

[Install]
WantedBy=multi-user.target
```

Activar:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now miapp
```

---

### 8. Nginx como reverse proxy

Crear `/etc/nginx/sites-available/miapp`:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

Activar y recargar:

```bash
sudo ln -s /etc/nginx/sites-available/miapp /etc/nginx/sites-enabled/
sudo rm /etc/nginx/sites-enabled/default
sudo systemctl restart nginx
```

La app Flask queda accesible en `http://192.168.x.x` sin especificar puerto.

---

## Stack actual

| Servicio | Descripción |
|---|---|
| Debian 12 (i386) | Sistema operativo base |
| OpenSSH | Acceso remoto por terminal |
| Tailscale | VPN para acceso desde fuera de la red local |
| Nginx | Servidor web y reverse proxy |
| Flask + Gunicorn | App Python como servicio systemd |

---

## Próximamente

- [ ] Bot de Telegram con Gemini AI
- [ ] Pi-hole — DNS bloqueador para la red local
- [ ] Gitea — repositorio Git privado
- [ ] Servidor de almacenamiento de fotos y videos

---

## Notas

- El Atom N450 no soporta instrucciones de 64 bits — usar siempre ISO y kernel **i386**
- Con 2GB de RAM el sistema corre holgado: ~107MB en idle con todos los servicios activos
- Tailscale arranca automáticamente como servicio del sistema, no requiere intervención manual