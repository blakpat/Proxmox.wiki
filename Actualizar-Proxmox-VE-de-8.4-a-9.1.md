
## Preparación del Sistema

### Paso 1: Verificar Versión Actual

```bash
pveversion
```

Debe mostrar al menos `pve-manager/8.4.1` o superior.

### Paso 2: Actualizar a la Última Versión de PVE 8.4

```bash
apt update
apt dist-upgrade

```

### Paso 3: Verificar Repositorios Actuales

```bash
cat /etc/apt/sources.list
cat /etc/apt/sources.list.d/pve-enterprise.list
```

Asegúrate de que todos apunten a **Bookworm** (PVE 8).



## Script de Verificación pve8to9

El script `pve8to9` analiza tu sistema y detecta posibles problemas.

### Ejecutar Verificación Básica

```bash
pve8to9
```

### Ejecutar Verificación Completa

```bash
pve8to9 --full
```

> **Recomendación**: Ejecuta `pve8to9 --full` antes de comenzar y después de cada paso de corrección.

### Problemas Comunes Detectados

El script puede detectar:
- Repositorios mal configurados
- Paquetes incompatibles
- Volúmenes LVM con autoactivación habilitada
- Problemas de configuración de red

**Corrige todos los problemas reportados antes de continuar.**

---

## Proceso de Actualización

### Paso 1: Migrar VMs/CTs Críticos (Clusters)

Si tienes un cluster, migra las VMs/CTs críticos a otros nodos:

```bash
# Ver VMs en el nodo
qm list

```
```
# Migrar VM (ejemplo)
qm migrate <VMID> <nodo-destino>

```

### Paso 2: Actualizar Repositorios a Trixie

#### 2.1. Actualizar Repositorio Base de Debian

```bash
sed -i 's/bookworm/trixie/g' /etc/apt/sources.list
```

#### 2.2. Verificar el Cambio

```bash
cat /etc/apt/sources.list
```

Debe mostrar `trixie` en lugar de `bookworm`.

---

### Paso 3: Configurar Repositorios de Proxmox VE 9

#### Opción A: Repositorio Enterprise (con suscripción)

```bash
cat > /etc/apt/sources.list.d/pve-enterprise.sources << EOF
Types: deb
URIs: https://enterprise.proxmox.com/debian/pve
Suites: trixie
Components: pve-enterprise
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```


#### Opción B: Repositorio No-Subscription (sin suscripción)

```bash
cat > /etc/apt/sources.list.d/proxmox.sources << EOF
Types: deb
URIs: http://download.proxmox.com/debian/pve
Suites: trixie
Components: pve-no-subscription
Signed-By: /usr/share/keyrings/proxmox-archive-keyring.gpg
EOF
```

### Paso 4: Actualizar Índice de Paquetes

```bash
apt update
```

> ⚠️ **IMPORTANTE**: Si hay errores aquí, NO continúes. Verifica los repositorios.

---

### Paso 5: Realizar la Actualización del Sistema

Este es el paso crítico. Puede tardar entre 5 y 60 minutos dependiendo del hardware.

```bash
apt dist-upgrade
```

#### Preguntas Durante la Actualización

Durante el proceso te preguntarán sobre archivos de configuración:

| Archivo | Recomendación |
|---------|---------------|
| `/etc/issue` | **No** (mantener versión actual) |
| `/etc/lvm/lvm.conf` | **Sí** (instalar versión del mantenedor) si no has hecho cambios |
| `/etc/ssh/sshd_config` | **Sí** (instalar versión del mantenedor) si no has personalizado |
| `/etc/default/grub` | **No** (mantener versión actual) si has hecho cambios en kernel |
| `/etc/chrony/chrony.conf` | **Sí** (instalar versión del mantenedor) si no has personalizado |



---

### Paso 6: Verificar y Reiniciar

#### Verificar Actualización

```bash
pve8to9
pveversion
```

Debe mostrar Proxmox VE 9.x.

#### Reiniciar el Sistema

```bash
reboot
```

> **IMPORTANTE**: El reinicio es obligatorio incluso si ya usabas kernel 6.14.

---

## Disclaimer

⚠️ **IMPORTANTE**:
- Esta guía se proporciona "tal cual" sin garantías
- **SIEMPRE** haz backups completos antes de cualquier actualización mayor
- Prueba el proceso en un entorno de pruebas idéntico primero
- Planifica ventanas de mantenimiento adecuadas
- Ten un plan de rollback preparado



<div align="center">

![Proxmox](https://img.shields.io/badge/Proxmox-8.4→9.1-orange?logo=proxmox)
![Debian](https://img.shields.io/badge/Debian-Bookworm→Trixie-red?logo=debian)
![Status](https://img.shields.io/badge/Status-Producción-success)

**📅 Última actualización:** 2025-12-01  
**✍️ Autor:** Guía de Actualización Proxmox VE  
**📖 Basada en:** [[Documentación Oficial de Proxmox](https://pve.proxmox.com/wiki/Upgrade_from_8_to_9)](https://pve.proxmox.com/wiki/Upgrade_from_8_to_9)

[[⬆️ Volver arriba](https://claude.ai/chat/eeb7b619-f6fd-44b2-a444-989203bf9601#gu%C3%ADa-actualizar-proxmox-ve-de-84-a-91)](#guía-actualizar-proxmox-ve-de-84-a-91) | [[📖 Índice principal](https://claude.ai/README.md)](../README.md)

</div>