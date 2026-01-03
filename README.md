# 🎬 Overseerr + Radarr + Prowlarr + qBittorrent Stack - NAS UGREEN DXP2800

**Documentación completa del sistema de descarga automática de películas instalado en tu UGREEN DXP2800**

---

## 📋 TABLA DE CONTENIDOS

1. [Información del Sistema](#información-del-sistema)
2. [URLs y Puertos](#urls-y-puertos)
3. [Credenciales](#credenciales)
4. [Estructura de Carpetas](#estructura-de-carpetas)
5. [Cómo Usar el Sistema](#cómo-usar-el-sistema)
6. [Configuración Actual](#configuración-actual)
7. [Troubleshooting](#troubleshooting)
8. [Comandos Útiles](#comandos-útiles)

---

## 📌 INFORMACIÓN DEL SISTEMA

### Hardware
- **Modelo:** UGREEN NASync DXP2800
- **SO:** UGOS Pro
- **IP del NAS:** `192.168.1.237`
- **Puerto SSH:** 22
- **Usuario:** admin / root

### Docker Setup
- **Método:** Docker Compose (CLI, sin Portainer)
- **Ruta docker-compose:** `/volume1/docker/Overseerr_Radarr_Prowlarr_qBittorrent/`
- **Restart Policy:** `unless-stopped` (arranca automáticamente al reiniciar)

---

## 🌐 URLs Y PUERTOS

| Servicio | URL | Puerto | Acceso |
|----------|-----|--------|--------|
| **Overseerr** | http://192.168.1.237:5055 | 5055 | Sin login |
| **Radarr** | http://192.168.1.237:7878 | 7878 | Sin login (protegido por auth local) |
| **Prowlarr** | http://192.168.1.237:9696 | 9696 | Sin login |
| **qBittorrent** | http://192.168.1.237:8080 | 8080 | Usuario: `admin` |

### Puertos Internos (Docker)
```
Overseerr:    5055 → 5055
Radarr:       7878 → 7878
Prowlarr:     9696 → 9696
qBittorrent:  8080 → 8080 (WebUI)
qBittorrent:  6881 → 6881 (torrent TCP/UDP)
```

---

## 🔐 CREDENCIALES

### Overseerr
```
Email: [tu_correo@ejemplo.com]
Username: admin
Password: [la que configuraste en setup]
```

### qBittorrent
```
Usuario: admin
Contraseña: [cambiaste en setup - originalmente: adminadmin]
```

### Radarr
```
Autenticación Local:
Usuario: admin
Contraseña: [configuraste en setup]

API Key: [obtén en Settings → General → API Key]
```

### Prowlarr
```
Sin autenticación requerida
API Key: [obtén en Settings → General → API Key]
```

---

## 📁 ESTRUCTURA DE CARPETAS

```
/volume1/docker/
└── Overseerr_Radarr_Prowlarr_qBittorrent/
    ├── docker-compose.yml          (archivo principal)
    ├── overseerr/
    │   └── config/                 (datos Overseerr)
    ├── radarr/
    │   └── config/                 (datos Radarr)
    ├── prowlarr/
    │   └── config/                 (datos Prowlarr)
    └── qbittorrent/
        └── config/                 (datos qBittorrent)

/volume1/docker/Media/             (datos de películas)
├── movies/                         (películas descargadas)
├── downloads/                      (carpeta temporal)
└── plex/                          (si tienes Plex)
```

---

## 🎬 CÓMO USAR EL SISTEMA

### Flujo Básico (Paso a Paso)

#### 1️⃣ BUSCAR Y SOLICITAR
```
1. Abrir Overseerr: http://192.168.1.237:5055
2. Click en "Discover"
3. Buscar película (ej: "The Matrix")
4. Click en película → "Request"
5. Verás lista de opciones disponibles
```

#### 2️⃣ ELEGIR CALIDAD Y TAMAÑO
```
Se mostrarán resultados como:
  
  2.1 GB - 1080p WEBDL - SPARKS (45 seeders)
  4.8 GB - 1080p Bluray - QxR (120 seeders)
  1.8 GB - 720p WEBDL - Various (200 seeders)

IMPORTANTE: Solo puedes elegir ENTRE 1.5GB - 10GB
```

#### 3️⃣ DESCARGAR
```
1. Click en opción que quieras
2. Click "Download"
3. Radarr enviará a qBittorrent
4. Descarga comienza
```

#### 4️⃣ MONITOREAR
```
En qBittorrent (http://192.168.1.237:8080):
  - Ver descarga en progreso
  - Status: "Downloading" → "Seeding" → "Completed"

En Radarr Activity → History:
  - Ver log completo del proceso
```

#### 5️⃣ VER EN PLEX
```
Cuando descarga termine:
1. Abre Plex
2. Library → Movies
3. Película debería aparecer automáticamente
4. Si no: Settings → Library → "Scan Library Now"
```

---

## ⚙️ CONFIGURACIÓN ACTUAL

### Overseerr
```
✅ Radarr conectado
✅ Plex conectado
✅ Prowlarr integrado
✅ Auto-búsqueda: DESACTIVADA
✅ Auto-aprobación: ACTIVADA
Idioma Discover: All Languages (Radarr filtra)
```

### Radarr
```
✅ Perfil de Calidad: "1.5GB-10GB Manual"
✅ Idioma: Spanish (Castilian) - SOLO español de España
✅ Calidades habilitadas:
   - Remux-2160p
   - Bluray-2160p
   - WEB 2160p
   - HDTV-2160p
   - Remux-1080p
   - Bluray-1080p
   - WEB 1080p
   - HDTV-1080p
   - Bluray-720p
   - WEB 720p
   - HDTV-720p

✅ Download Client: qBittorrent
✅ Búsqueda automática: DESACTIVADA (solo bajo demanda)
✅ Root Folder: /movies
```

### Radarr - Límites de Tamaño (MB/min para película 2h = 120 min)
```
WEBDL-1080p:    Min 12.5 MB/min (1.5GB), Max 25 MB/min (3GB)
Bluray-1080p:   Min 42 MB/min (5GB), Max 85 MB/min (10GB)
Remux-1080p:    Min 60 MB/min (7GB), Max 130 MB/min (15GB)
WEBDL-720p:     Min 6 MB/min (0.7GB), Max 12 MB/min (1.4GB)
Bluray-720p:    Min 20 MB/min (2.3GB), Max 40 MB/min (4.7GB)
HDTV-720p:      Min 3 MB/min (0.35GB), Max 8 MB/min (0.94GB)
```

### Prowlarr
```
✅ Indexadores configurados:
   - EliteTorrent-wf (Público, Español)
   - MoviesDVDR (Público, Español)
   - Nyaa.si (Público, Anime)
   - [Otros que añadiste]

✅ Aplicación sincronizada: Radarr
✅ Sync Profile: Standard (RSS, Auto Search, Interactive Search)
```

### qBittorrent
```
✅ Puerto WebUI: 8080
✅ Carpeta descargas: /downloads
✅ Categoría: radarr
✅ Usuario: admin
✅ Contraseña: [configurada]
```

---

## 🎯 FLUJO TÉCNICO DETRÁS DE ESCENAS

```
┌─────────────┐
│  Overseerr  │  (interfaz bonita tipo Netflix)
│  :5055      │
└──────┬──────┘
       │ solicita película en español
       ↓
┌──────────────┐
│   Radarr     │  (motor inteligente)
│   :7878      │  - Filtra idioma español
└──────┬───────┘  - Filtra tamaño 1.5GB-10GB
       │          - Busca en indexadores
       ↓
┌──────────────┐
│  Prowlarr    │  (buscador)
│  :9696       │  - Consulta indexadores
└──────┬───────┘  - Retorna opciones
       │
       ├→ EliteTorrent-wf
       ├→ MoviesDVDR
       └→ Nyaa.si
       
       ↓ (radarr elige mejor opción)
       
┌──────────────┐
│ qBittorrent  │  (descargador)
│ :8080        │  - Descarga torrent
└──────────────┘  - Pone en /downloads
                  - Radarr mueve a /movies
                  
       ↓
┌──────────────┐
│    Plex      │  (reproductor)
│ :32400       │  - Lee películas de /movies
└──────────────┘  - Las muestra en biblioteca
```

---

## 🔧 CONFIGURACIÓN DE ARRANQUE AUTOMÁTICO

```bash
# Verificar que reinicia solo
docker inspect overseerr | grep -i "restartpolicy" -A 3

# Resultado esperado:
# "RestartPolicy": {
#     "Name": "unless-stopped",
#     "MaximumRetryCount": 0
# }

✅ Si ves "unless-stopped" → Arranca automáticamente al reiniciar NAS
```

---

## 📊 REQUISITOS DE DISCO

```
Configuración mínima recomendada:
- /volume1/docker/: ~5GB (configuraciones)
- /movies/: Mínimo 500GB (películas)
- /downloads/: Mínimo 100GB (carpeta temporal)

Ejemplo con películas de 1.5GB-10GB:
- 100 películas 1080p = ~400GB
- 200 películas 720p = ~300GB
- Total ~700GB recomendado
```

---

## 🚨 TROUBLESHOOTING

### Problema: "No encuentro películas en español"
```
1. Verifica que Radarr tiene Language: Spanish
2. Verifica que Prowlarr tiene indexadores españoles activos
3. Intenta con película más popular (ej: Volver, El Secreto de Sus Ojos)
4. Añade más calidades 720p/480p (hay más releases)
```

### Problema: "Descarga muy lenta"
```
1. Verifica que hay suficientes seeders (>10 seeders)
2. Verifica tu velocidad ISP: speedtest.net
3. Cancela descarga, intenta otro resultado con más seeders
4. En qBittorrent: busca Upload Speed
```

### Problema: "Película descargó pero no aparece en Plex"
```
1. Espera 2-5 minutos (Radarr está moviendo archivos)
2. En Plex: Settings → Library → "Scan Library Now"
3. Recarga página Plex (F5)
4. Si aún no aparece:
   - Radarr → Activity → History → verifica si dice "Imported"
   - qBittorrent → verifica archivo en /downloads
```

### Problema: "Contenedor no arranca después de reiniciar"
```
1. SSH a NAS:
   cd /volume1/docker/Overseerr_Radarr_Prowlarr_qBittorrent/
   
2. Levantar manualmente:
   docker-compose up -d
   
3. Verificar estado:
   docker-compose ps
```

### Problema: "Descarga películas de 20GB en lugar de 1.5-10GB"
```
Posible causa: Perfil de calidad mal configurado
Solución:
1. Radarr → Settings → Profiles → "1.5GB-10GB Manual"
2. Verifica que TODOS los límites de tamaño están correctos
3. Guarda
4. Cancela descarga actual y busca de nuevo
```

---

## 💻 COMANDOS ÚTILES

### Ver estado de contenedores
```bash
docker-compose ps
```

### Ver logs en tiempo real
```bash
docker-compose logs -f

# O de un contenedor específico
docker-compose logs -f radarr
docker-compose logs -f qbittorrent
```

### Ver consumo de recursos
```bash
docker stats
```

### Reiniciar un contenedor
```bash
docker-compose restart radarr
docker-compose restart overseerr
docker-compose restart prowlarr
docker-compose restart qbittorrent
```

### Reiniciar todos
```bash
docker-compose restart
```

### Parar todo (sin borrar datos)
```bash
docker-compose down
```

### Levantar de nuevo
```bash
docker-compose up -d
```

### Actualizar imágenes y reiniciar
```bash
docker-compose pull
docker-compose up -d
```

### Obtener API Key de Radarr (desde SSH)
```bash
cd /volume1/docker/Overseerr_Radarr_Prowlarr_qBittorrent/radarr/config
cat config.xml | grep -i apikey
```

### Ver espacio en disco
```bash
df -h /volume1/

# Para ver carpeta de descargas
du -sh /volume1/docker/Media/downloads/
du -sh /volume1/docker/Media/movies/
```

---

## 📈 PRÓXIMOS PASOS (Opcional)

### 1. Configurar VPN en qBittorrent (para torrents públicos)
```
- qBittorrent → Options → VPN
- Usar Mullvad (gratis) o NordVPN/ExpressVPN
```

### 2. Añadir más indexadores privados
```
- Si tienes acceso a trackers privados españoles
- Prowlarr → Add Indexer → [tracker privado]
- Proporcionar credenciales
```

### 3. Backup de configuraciones
```bash
# Crear backup
tar -czf config_backup_$(date +%Y%m%d).tar.gz \
  /volume1/docker/Overseerr_Radarr_Prowlarr_qBittorrent/*/config

# Restaurar desde backup
tar -xzf config_backup_YYYYMMDD.tar.gz -C /volume1/docker/
```

### 4. Monitoreo y notificaciones
```
- Radarr → Settings → Notifications
- Configurar email/webhook para avisos de descargas
```

### 5. Actualización automática de imágenes
```bash
# Script para actualizar semanal (crontab)
0 3 * * 0 cd /volume1/docker/Overseerr_Radarr_Prowlarr_qBittorrent && \
  docker-compose pull && docker-compose up -d
```

---

## 📚 REFERENCIAS RÁPIDAS

### URLs de Documentación Oficial
- **Overseerr:** https://docs.overseerr.dev
- **Radarr:** https://wiki.servarr.com/radarr
- **Prowlarr:** https://wiki.servarr.com/prowlarr
- **qBittorrent:** https://www.qbittorrent.org

### Imágenes Docker Utilizadas
```
overseerr:latest              (sctx/overseerr)
radarr:latest                 (lscr.io/linuxserver/radarr)
prowlarr:latest               (lscr.io/linuxserver/prowlarr)
qbittorrent:latest            (lscr.io/linuxserver/qbittorrent)
```

---

## 📝 NOTAS IMPORTANTES

1. **Privacidad:** Estás usando torrents públicos (EliteTorrent-wf, MoviesDVDR, etc.). Considera usar **VPN** si es obligatorio en tu región.

2. **Idioma:** Sistema configurado para **español de España ÚNICAMENTE** (no latino). Si quieres español latino también, cambia en Radarr → Profiles.

3. **Tamaño:** Los límites de 1.5GB-10GB son para películas de ~2 horas. Películas más largas pueden exceder estos límites.

4. **Seeders:** Busca siempre descargas con **10+ seeders** para evitar descargas lentas.

5. **Espacio:** Verifica regularmente `/volume1/docker/Media/downloads/` para limpiar archivos antiguos.

6. **Actualización:** Docker mantiene las imágenes actualizadas. Ejecuta `docker-compose pull && docker-compose up -d` mensualmente.

---

## 📞 SOPORTE RÁPIDO

**Si algo no funciona:**

1. Primero, verifica logs: `docker-compose logs -f`
2. Reinicia contenedores: `docker-compose restart`
3. Revisa configuración en cada servicio (Settings)
4. Busca en documentación oficial de cada proyecto
5. Verifica que URLs/puertos sean accesibles desde tu PC

---

## ✅ CHECKLIST DE VERIFICACIÓN MENSUAL

```
☐ Verificar espacio en disco (/movies y /downloads)
☐ Revisar que todos los contenedores están "Up"
☐ Probar una descarga completa (inicio a fin)
☐ Verificar que Plex está sincronizado
☐ Actualizar imágenes Docker (docker-compose pull)
☐ Revisar logs de errores
☐ Limpiar /downloads de archivos incompletos
```

---

**Documento generado:** 01/01/2026  
**Stack versión:** Estable  
**NAS:** UGREEN DXP2800 (UGOS Pro)

---

*Para más información o cambios, edita este archivo o accede a los Settings de cada aplicación.*
