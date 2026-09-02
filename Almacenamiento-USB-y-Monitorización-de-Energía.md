# Monitorización de Consumo Eléctrico (W / kWh), Temperaturas y CPU en Proxmox VE

Esta guía documenta la integración de métricas de **consumo de energía en tiempo real (Vatios)**, **energía acumulada diaria y mensual (kWh)**, **temperaturas (CPU y NVMe)** y **frecuencia de reloj de la CPU** directamente en la interfaz web de **Proxmox VE** (`Node -> Summary`).

## 📑 Tabla de Contenidos
- [1. Visión General y Métricas Integradas](#1-visión-general-y-métricas-integradas)
- [2. Requisitos y Permisos de Hardware (Intel RAPL)](#2-requisitos-y-permisos-de-hardware-intel-rapl)
- [3. Servicio en Segundo Plano para Seguimiento de kWh](#3-servicio-en-segundo-plano-para-seguimiento-de-kwh)
- [4. Script Colector de Sensores](#4-script-colector-de-sensores)
- [5. Modificación del Backend de Proxmox API (`Nodes.pm`)](#5-modificación-del-backend-de-proxmox-api-nodespm)
- [6. Modificación del Frontend Web (`pvemanagerlib.js`)](#6-modificación-del-frontend-web-pvemanagerlibjs)
- [7. Aplicación de Cambios y Verificación](#7-aplicación-de-cambios-y-verificación)
- [8. Restauración / Rollback](#8-restauración--rollback)


## 1. Visión General y Métricas Integradas

El mod agrega tarjetas de métricas en el panel **`Node -> Summary`** debajo de la información del procesador:

| Métrica | Descripción | Origen / Sensor |
|---|---|---|
| **Consumo instantáneo** | Vatios (W) en tiempo real consumidos por la CPU/SoC | Intel RAPL (`energy_uj`) |
| **Energía consumida hoy** | Total de energía acumulada en el día actual (kWh) | `pve-power-tracker.service` |
| **Energía acumulada en el mes / total** | Total de energía acumulada en el mes en curso (kWh) | `pve-power-tracker.service` |
| **CPU Temperature** | Temperatura del socket (*Package*) y núcleos individuales | `coretemp` (`lm-sensors`) |
| **NVMe Temperature** | Temperatura del disco SSD NVMe | `nvme` hwmon sensor |
| **CPU Frequency** | Frecuencia de reloj actual de los núcleos (GHz) | `cpufreq/scaling_cur_freq` |

---

## 2. Requisitos y Permisos de Hardware (Intel RAPL)

Por motivos de seguridad del kernel de Linux (mitigación de ataques de canal lateral como Platypus), `/sys/class/powercap/intel-rapl` solo es legible por `root` por defecto. Para que el servidor web de Proxmox (`www-data`) pueda consultar la energía:

### 2.1. Instalar dependencias de sensores
```bash
apt-get update && apt-get install -y lm-sensors
```

### 2.2. Configurar permisos persistentes para el sensor de energía
Crear una regla UDEV y un archivo tmpfiles para garantizar permisos de lectura tras cada reinicio:

```bash
# Regla UDEV para powercap
cat << 'EOF' > /etc/udev/rules.d/99-powercap.rules
ACTION=="add|change", SUBSYSTEM=="powercap", RUN+="/bin/chmod -R a+r /sys/class/powercap"
EOF

# Configuración tmpfiles
cat << 'EOF' > /etc/tmpfiles.d/powercap.conf
z /sys/class/powercap/intel-rapl*/* 0444 root root -
z /sys/class/powercap/intel-rapl*/*/* 0444 root root -
EOF

# Aplicar permisos inmediatos
chmod -R a+r /sys/class/powercap/
```

---

## 3. Servicio en Segundo Plano para Seguimiento de kWh

El contador interno de microjulios de Intel RAPL se reinicia periódicamente al llegar al valor máximo (`max_energy_range_uj`). Para calcular el acumulado continuo en **kWh**:

### 3.1. Script del demonio (`/usr/local/bin/pve-power-tracker.py`)
```python
#!/usr/bin/env python3
import time
import os
import json
import signal
import sys
from datetime import datetime

DATA_DIR = "/var/lib/pve-power-tracker"
PERSISTENT_FILE = os.path.join(DATA_DIR, "power_stats.json")
RUN_FILE = "/run/pve_power_stats.json"
RAPL_ENERGY = "/sys/class/powercap/intel-rapl:0/energy_uj"
RAPL_MAX = "/sys/class/powercap/intel-rapl:0/max_energy_range_uj"

running = True

def handle_signal(sig, frame):
    global running
    running = False

signal.signal(signal.SIGTERM, handle_signal)
signal.signal(signal.SIGINT, handle_signal)

def load_data():
    os.makedirs(DATA_DIR, exist_ok=True)
    today_str = datetime.now().strftime("%Y-%m-%d")
    month_str = datetime.now().strftime("%Y-%m")
    
    default_data = {
        "today_kwh": 0.0,
        "month_kwh": 0.0,
        "total_kwh": 0.0,
        "today_date": today_str,
        "month_date": month_str,
        "current_watts": 0.0,
        "last_update": time.time()
    }
    
    if os.path.exists(PERSISTENT_FILE):
        try:
            with open(PERSISTENT_FILE, "r") as f:
                saved = json.load(f)
                if saved.get("today_date") != today_str:
                    saved["today_kwh"] = 0.0
                    saved["today_date"] = today_str
                if saved.get("month_date") != month_str:
                    saved["month_kwh"] = 0.0
                    saved["month_date"] = month_str
                default_data.update(saved)
        except Exception:
            pass
            
    return default_data

def save_data(data):
    try:
        tmp_run = RUN_FILE + ".tmp"
        with open(tmp_run, "w") as f:
            json.dump(data, f)
        os.chmod(tmp_run, 0o644)
        os.replace(tmp_run, RUN_FILE)
    except Exception:
        pass

def save_persistent(data):
    try:
        tmp_p = PERSISTENT_FILE + ".tmp"
        with open(tmp_p, "w") as f:
            json.dump(data, f)
        os.replace(tmp_p, PERSISTENT_FILE)
    except Exception:
        pass

def get_max_energy():
    if os.path.exists(RAPL_MAX):
        try:
            return int(open(RAPL_MAX).read().strip())
        except Exception:
            pass
    return 262143328850

def main():
    data = load_data()
    max_energy = get_max_energy()
    
    try:
        last_e = int(open(RAPL_ENERGY).read().strip())
    except Exception:
        last_e = 0
    last_t = time.time()
    last_save_persistent = last_t

    while running:
        time.sleep(3.0)
        now_t = time.time()
        dt = now_t - last_t
        
        if not os.path.exists(RAPL_ENERGY) or dt <= 0:
            continue
            
        try:
            current_e = int(open(RAPL_ENERGY).read().strip())
        except Exception:
            continue
            
        de = current_e - last_e
        if de < 0:
            de += max_energy
            
        if 0 <= de < max_energy and dt < 60.0:
            watts = (de / dt) / 1e6
            delta_kwh = de / 3600000000000.0
            
            today_str = datetime.now().strftime("%Y-%m-%d")
            month_str = datetime.now().strftime("%Y-%m")
            if data["today_date"] != today_str:
                data["today_kwh"] = 0.0
                data["today_date"] = today_str
            if data["month_date"] != month_str:
                data["month_kwh"] = 0.0
                data["month_date"] = month_str
                
            data["today_kwh"] += delta_kwh
            data["month_kwh"] += delta_kwh
            data["total_kwh"] += delta_kwh
            data["current_watts"] = round(watts, 1)
            data["last_update"] = now_t
            
            save_data(data)
            
            if now_t - last_save_persistent >= 60.0:
                save_persistent(data)
                last_save_persistent = now_t

        last_e = current_e
        last_t = now_t

    save_persistent(data)
    save_data(data)

if __name__ == "__main__":
    main()
```

### 3.2. Servicio Systemd (`/etc/systemd/system/pve-power-tracker.service`)
```ini
[Unit]
Description=Proxmox Power and Energy Tracker
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/python3 /usr/local/bin/pve-power-tracker.py
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
```

Habilitar e iniciar el servicio:
```bash
chmod +x /usr/local/bin/pve-power-tracker.py
systemctl daemon-reload
systemctl enable --now pve-power-tracker.service
```

---

## 4. Script Colector de Sensores

Este script es consultado por la API de Proxmox para obtener todas las métricas en un solo payload JSON:

### `/usr/local/bin/pve-sensor-info.py`
```python
#!/usr/bin/env python3
import time
import json
import os
import glob

RUN_FILE = "/run/pve_power_stats.json"

def format_kwh(val):
    if val < 0.01:
        return f"{val:.3f} kWh"
    return f"{val:.2f} kWh"

def get_cpu_temp():
    temps = []
    for p in sorted(glob.glob('/sys/devices/platform/coretemp.0/hwmon/hwmon*/temp*_input')):
        try:
            label_file = p.replace('_input', '_label')
            label = open(label_file).read().strip() if os.path.exists(label_file) else 'Core'
            val = float(open(p).read().strip()) / 1000.0
            temps.append(f"{label}: {val:.1f}°C")
        except Exception:
            pass
    return ' | '.join(temps) if temps else 'N/A'

def get_nvme_temp():
    temps = []
    for p in sorted(glob.glob('/sys/class/nvme/nvme*/hwmon*/temp1_input')):
        try:
            val = float(open(p).read().strip()) / 1000.0
            temps.append(f"{val:.1f}°C")
        except Exception:
            pass
    return ' | '.join(temps) if temps else 'N/A'

def get_cpu_freq():
    freqs = []
    for p in sorted(glob.glob('/sys/devices/system/cpu/cpu[0-9]*/cpufreq/scaling_cur_freq')):
        try:
            val = int(open(p).read().strip()) / 1000.0
            freqs.append(val)
        except Exception:
            pass
    if freqs:
        avg_ghz = sum(freqs) / len(freqs) / 1000.0
        return f"{avg_ghz:.2f} GHz"
    return 'N/A'

def get_power_info():
    watts = "N/A"
    today_kwh = "0.000 kWh"
    month_kwh = "0.000 kWh"
    
    if os.path.exists(RUN_FILE):
        try:
            with open(RUN_FILE, "r") as f:
                d = json.load(f)
                if "current_watts" in d:
                    watts = f"{d['current_watts']:.1f} W"
                if "today_kwh" in d:
                    today_kwh = format_kwh(float(d['today_kwh']))
                if "month_kwh" in d:
                    month_kwh = format_kwh(float(d['month_kwh']))
                return watts, today_kwh, month_kwh
        except Exception:
            pass
            
    # Cálculo directo de respaldo
    rapl_file = '/sys/class/powercap/intel-rapl:0/energy_uj'
    if os.path.exists(rapl_file):
        try:
            e1 = int(open(rapl_file).read().strip())
            time.sleep(0.08)
            e2 = int(open(rapl_file).read().strip())
            w = ((e2 - e1) / 0.08) / 1e6
            if w >= 0:
                watts = f"{w:.1f} W"
        except Exception:
            pass
            
    return watts, today_kwh, month_kwh

if __name__ == '__main__':
    w, today, month = get_power_info()
    data = {
        'cputemp': get_cpu_temp(),
        'nvmetemp': get_nvme_temp(),
        'cpuhz': get_cpu_freq(),
        'cpupower': w,
        'energy_today': today,
        'energy_month': month
    }
    print(json.dumps(data))
```

Dar permisos de ejecución:
```bash
chmod +x /usr/local/bin/pve-sensor-info.py
```

---

## 5. Modificación del Backend de Proxmox API (`Nodes.pm`)

1. **Crear copia de seguridad del original:**
   ```bash
   cp /usr/share/perl5/PVE/API2/Nodes.pm /usr/share/perl5/PVE/API2/Nodes.pm.bak_original
   ```

2. **Añadir la llamada a los sensores en `/usr/share/perl5/PVE/API2/Nodes.pm`:**
   Justo antes de la línea `return $res;` en el método `status`:

   ```perl
        eval {
            my $sensor_out = `/usr/local/bin/pve-sensor-info.py 2>/dev/null`;
            if ($sensor_out) {
                my $s = eval { decode_json($sensor_out) };
                if ($s && ref($s) eq 'HASH') {
                    $res->{cputemp} = $s->{cputemp} if defined $s->{cputemp};
                    $res->{nvmetemp} = $s->{nvmetemp} if defined $s->{nvmetemp};
                    $res->{cpuhz} = $s->{cpuhz} if defined $s->{cpuhz};
                    $res->{cpupower} = $s->{cpupower} if defined $s->{cpupower};
                    $res->{energy_today} = $s->{energy_today} if defined $s->{energy_today};
                    $res->{energy_month} = $s->{energy_month} if defined $s->{energy_month};
                }
            }
        };

        return $res;
   ```

3. **Verificar sintaxis de Perl:**
   ```bash
   perl -c /usr/share/perl5/PVE/API2/Nodes.pm
   # Salida esperada: syntax OK
   ```

---

## 6. Modificación del Frontend Web (`pvemanagerlib.js`)

1. **Crear copia de seguridad del original:**
   ```bash
   cp /usr/share/pve-manager/js/pvemanagerlib.js /usr/share/pve-manager/js/pvemanagerlib.js.bak_original
   ```

2. **Editar `PVE.node.StatusView` en `/usr/share/pve-manager/js/pvemanagerlib.js`:**
   * Aumentar la altura del contenedor (de `350` a `550`):
     ```javascript
     Ext.define('PVE.node.StatusView', {
         extend: 'Proxmox.panel.StatusView',
         alias: 'widget.pveNodeStatus',

         height: 550,
     ```

   * Añadir las filas de los sensores dentro de `items: [...]` (después del widget `cpus`):
     ```javascript
        {
            itemId: 'cpupower',
            colspan: 2,
            iconCls: 'fa fa-fw fa-bolt',
            title: gettext('Consumo instantáneo'),
            printBar: false,
            textField: 'cpupower',
            renderer: (value) => value || 'N/A',
            value: '',
        },
        {
            itemId: 'energy_today',
            colspan: 2,
            iconCls: 'fa fa-fw fa-plug',
            title: gettext('Energía consumida hoy'),
            printBar: false,
            textField: 'energy_today',
            renderer: (value) => value || '0.00 kWh',
            value: '',
        },
        {
            itemId: 'energy_month',
            colspan: 2,
            iconCls: 'fa fa-fw fa-area-chart',
            title: gettext('Energía acumulada en el mes / total'),
            printBar: false,
            textField: 'energy_month',
            renderer: (value) => value || '0.00 kWh',
            value: '',
        },
        {
            itemId: 'cputemp',
            colspan: 2,
            iconCls: 'fa fa-fw fa-thermometer-half',
            title: gettext('CPU Temperature'),
            printBar: false,
            textField: 'cputemp',
            renderer: (value) => value || 'N/A',
            value: '',
        },
        {
            itemId: 'nvmetemp',
            colspan: 2,
            iconCls: 'fa fa-fw fa-thermometer-half',
            title: gettext('NVMe Temperature'),
            printBar: false,
            textField: 'nvmetemp',
            renderer: (value) => value || 'N/A',
            value: '',
        },
        {
            itemId: 'cpuhz',
            colspan: 2,
            iconCls: 'fa fa-fw fa-tachometer',
            title: gettext('CPU Frequency'),
            printBar: false,
            textField: 'cpuhz',
            renderer: (value) => value || 'N/A',
            value: '',
        },
     ```

---

## 7. Aplicación de Cambios y Verificación

1. **Reiniciar el servidor proxy web de Proxmox:**
   ```bash
   systemctl restart pveproxy
   ```

2. **Probar la API desde terminal:**
   ```bash
   pvesh get /nodes/proxmox/status --output-format json
   ```
   *Debe responder con `cpupower`, `energy_today`, `energy_month`, `cputemp`, `nvmetemp` y `cpuhz`.*

3. **Verlo en el navegador:**
   * Abre `https://<ip-proxmox>:8006/`
   * Realiza una **recarga forzada de caché**:
     * **Windows/Linux:** `Ctrl + F5` o `Ctrl + Shift + R`
     * **macOS:** `Cmd + Shift + R`
   * Navega a tu nodo en el panel izquierdo y haz clic en **`Summary`**.

---

## 8. Restauración / Rollback

Si tras una actualización mayor de Proxmox deseas volver al estado de fábrica original:

```bash
cp /usr/share/perl5/PVE/API2/Nodes.pm.bak_original /usr/share/perl5/PVE/API2/Nodes.pm
cp /usr/share/pve-manager/js/pvemanagerlib.js.bak_original /usr/share/pve-manager/js/pvemanagerlib.js
systemctl restart pveproxy
```
