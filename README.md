# 🛡️ AdGuard Home: DNS Filtering con Docker

Este proyecto forma parte de la práctica de **Tallafocs** para el Ciclo Formativo **ASIC**. El objetivo es desplegar un servidor DNS centralizado capaz de filtrar publicidad, rastreadores y malware a nivel de red utilizando **Docker Compose**.

## 🚀 Desplegament

Para iniciar el servicio, asegúrate de tener Docker instalado y ejecuta:

```bash
docker-compose up -d
```

Esto desplegará un contenedor con la imagen oficial de AdGuard Home, persistiendo los datos en las carpetas local `workdir` y `confdir`.

## ⚙️ Configuració

1.  **Acceso al Panel Web**: Una vez iniciado, accede a `http://localhost:3000` para completar la configuración inicial.
2.  **Configuración de Red**:
    *   **Puerto DNS**: 53 (TCP/UDP)
    *   **Puerto de Administración**: 3000 (TCP)
3.  **Configuración DNS en el Host**:
    *   Para Windows: Ve a *Configuración de Red e Internet* > *Ethernet/Wi-Fi* > *Propiedades de IP* y establece la dirección IP del servidor (o `127.0.0.1` si estás en local) como DNS preferido.

## 📋 Llistes de Filtre Recomanades

En el panel de AdGuard, se han activado las siguientes listas para maximizar la seguridad:
- **AdGuard DNS filter**: Bloqueo general de publicidad.
- **OISD**: Una lista completa y optimizada contra rastreo.
- **Peter Lowe's List**: Bloqueo de servidores de anuncios y seguimiento conocidos.

## 📊 Demostració de Bloqueig

Para verificar que el sistema funciona correctamente, puedes intentar resolver un dominio de rastreo conocido desde la terminal:

```bash
nslookup ads.tracker.com 127.0.0.1
```

Si el filtrado es exitoso, la respuesta debería ser `0.0.0.0` o la IP de bloqueo configurada.

## 📸 Evidències del Funcionament

A continuació se mostren les captures del panell d'administración que demostren que el sistema está correctament configurat i actiu:

### 1. Panell de Control (Dashboard)
![Dashboard](./img/dashboard.png)
*Estat general del servidor i resum de consultes.*

### 2. Llistes de Bloqueig (Filtres)
![Filters](./img/filters.png)
*Configuració de les llistes de bloqueig actives.*

### 3. Configuració DNS
![DNS Settings](./img/dns_settings.png)
*Configuració dels servidors upstream.*

---
**Pràctica realitzada per al curs 2025-2026**
*Institut El Calamot · 0378 Tallafocs*
