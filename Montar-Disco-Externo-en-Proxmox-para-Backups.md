# Guía: Montar Disco Externo en Proxmox para Backups

## Descripción
Esta guía explica cómo montar un nuevo disco externo en Proxmox VE para realizar copias de seguridad, sin perder los datos existentes en el disco.

## Requisitos Previos
- Acceso root al servidor Proxmox
- Disco externo conectado al servidor
- Acceso SSH o consola del host Proxmox

## Paso 1: Identificar el Disco

Primero, necesitamos identificar el nuevo disco externo conectado:

```bash
lsblk
```

O para más detalles:

```bash
fdisk -l
```

Busca tu disco (por ejemplo: `/dev/sdb`, `/dev/sdc`, etc.). Anota el nombre del dispositivo.

## Paso 2: Verificar el Sistema de Archivos

Comprueba si el disco ya tiene un sistema de archivos:

```bash
blkid /dev/sdX
```

Reemplaza `sdX` con tu disco (ejemplo: `sdb`).

Si el disco tiene datos y muestra un filesystem (ext4, ntfs, etc.), **NO lo formatees**.

## Paso 3: Crear Punto de Montaje

Crea un directorio donde montarás el disco:

```bash
mkdir -p /mnt/backup-externo
```

Puedes usar el nombre que prefieras en lugar de `backup-externo`.

## Paso 4: Montar el Disco Temporalmente

Monta el disco para probar:

```bash
mount /dev/sdX1 /mnt/backup-externo
```

**Nota:** Si tu disco no tiene particiones, usa `/dev/sdX` directamente (sin el número).

Verifica que se montó correctamente:

```bash
df -h | grep backup-externo
```

Comprueba que puedes ver tus datos:

```bash
ls -la /mnt/backup-externo
```

## Paso 5: Obtener el UUID del Disco

Para un montaje permanente, necesitamos el UUID:

```bash
blkid /dev/sdX1
```

Copia el UUID que aparece (ejemplo: `UUID="1234-5678-90ab-cdef"`).

## Paso 6: Configurar Montaje Automático

Edita el archivo `/etc/fstab`:

```bash
nano /etc/fstab
```

Añade esta línea al final (reemplaza el UUID con el tuyo):

```
UUID=tu-uuid-aqui  /mnt/backup-externo  ext4  defaults,nofail  0  2
```

**Opciones del campo de sistema de archivos:**
- Si es ext4, usa `ext4`
- Si es NTFS, usa `ntfs-3g`
- Si es exFAT, usa `exfat` (puede requerir instalar `exfat-fuse`)

**Explicación de opciones:**
- `defaults`: opciones de montaje estándar
- `nofail`: el sistema arrancará aunque el disco no esté conectado
- `0 2`: opciones de dump y fsck

Guarda el archivo (Ctrl+O, Enter, Ctrl+X en nano).

## Paso 7: Probar el Montaje Automático

Desmonta el disco:

```bash
umount /mnt/backup-externo
```

Monta todos los sistemas de archivos en fstab:

```bash
mount -a
```

Verifica que se montó correctamente:

```bash
df -h | grep backup-externo
ls -la /mnt/backup-externo
```

## Paso 8: Configurar en Proxmox para Backups

### Opción A: Usar como Directorio de Almacenamiento

En la interfaz web de Proxmox:

1. Ve a **Datacenter → Storage → Add → Directory**
2. Configura:
   - **ID:** backup-externo (o el nombre que prefieras)
   - **Directory:** /mnt/backup-externo
   - **Content:** Selecciona "VZDump backup file"
   - **Nodes:** Selecciona el nodo donde está montado
3. Haz clic en **Add**

### Opción B: Línea de Comandos

```bash
pvesm add dir backup-externo --path /mnt/backup-externo --content backup
```

## Paso 9: Verificar el Almacenamiento

Verifica que Proxmox reconoce el almacenamiento:

```bash
pvesm status
```

Deberías ver tu nuevo almacenamiento listado.

## Realizar un Backup de Prueba

Prueba hacer un backup manual de una VM o contenedor:

1. En la interfaz web, selecciona una VM/CT
2. Ve a **Backup → Backup now**
3. Selecciona tu nuevo almacenamiento
4. Configura las opciones y ejecuta el backup

## Solución de Problemas

### El disco no se monta automáticamente al reiniciar

Verifica que la línea en `/etc/fstab` es correcta:
```bash
cat /etc/fstab | grep backup-externo
```

### Error de permisos al hacer backup

Verifica los permisos:
```bash
ls -ld /mnt/backup-externo
```

Ajusta si es necesario:
```bash
chmod 755 /mnt/backup-externo
```

### El disco aparece como "read-only"

Remonta con permisos de escritura:
```bash
mount -o remount,rw /mnt/backup-externo
```

### Verificar logs de errores

```bash
dmesg | grep sdX
journalctl -xe
```

## Comandos Útiles

**Ver todos los discos y particiones:**
```bash
lsblk -f
```

**Ver uso de espacio:**
```bash
df -h
```

**Ver información del disco:**
```bash
smartctl -a /dev/sdX
```

**Desmontar manualmente:**
```bash
umount /mnt/backup-externo
```

**Ver todos los almacenamientos de Proxmox:**
```bash
pvesm status
```

## Backup de Configuración

Guarda una copia de tu configuración:
```bash
cp /etc/fstab /etc/fstab.backup
```

---

**Autor:** Guía para montaje de discos externos en Proxmox  
**Versión:** 1.0  
**Fecha:** 2024  
**Licencia:** MIT