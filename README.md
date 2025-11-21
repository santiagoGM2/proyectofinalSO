# Proyecto DataExplorer

## Sistema de Monitoreo en Infraestructura Virtualizada

Proyecto final de Sistemas Operativos que implementa una infraestructura virtualizada completa con sistema de monitoreo automatizado mediante Vagrant, Ansible, Nginx, Prometheus y Grafana.

---

## Tabla de Contenido

- [Descripción](#descripción)
- [Características](#características)
- [Arquitectura](#arquitectura)
- [Requisitos Previos](#requisitos-previos)
- [Instalación](#instalación)
- [Uso](#uso)
- [Pruebas de Carga](#pruebas-de-carga)
- [Resultados](#resultados)
- [Estructura del Proyecto](#estructura-del-proyecto)
- [Troubleshooting](#troubleshooting)
- [Contribuidores](#contribuidores)
- [Referencias](#referencias)

---

## Descripción

DataExplorer es un proyecto educativo que implementa un entorno de desarrollo y pruebas completamente automatizado, demostrando competencias en:

- Infraestructura como Código (IaC) con Vagrant
- Automatización de configuración con Ansible
- Administración de servidor web Nginx
- Monitoreo en tiempo real con Prometheus
- Visualización de métricas con Grafana
- Análisis de rendimiento con Apache JMeter

### Objetivo

Crear un entorno virtualizado que permite provisión rápida de infraestructura, monitoreo continuo de recursos, análisis de rendimiento bajo carga y reproducibilidad garantizada del sistema completo.

---

## Características

- 2 Máquinas Virtuales con Ubuntu 22.04 LTS
- Aprovisionamiento automático con Ansible
- Servidor web Nginx con página personalizada
- Node Exporter para exportación de métricas del sistema
- Prometheus recolectando métricas cada 15 segundos
- Grafana con dashboard Node Exporter Full preconfigurado
- Red privada 192.168.56.0/24 para comunicación entre VMs
- Port forwarding para acceso desde máquina host
- Pruebas de carga validadas con Apache JMeter

---

## Arquitectura

```
┌─────────────────────────────────────────────────────────────┐
│                    Host Machine (Windows)                    │
│  ┌────────────────────────────────────────────────────┐     │
│  │              VirtualBox Hypervisor                  │     │
│  │                                                      │     │
│  │  ┌────────────────┐        ┌────────────────┐     │     │
│  │  │   webserver    │        │   monitoring   │     │     │
│  │  │ 192.168.56.10  │◄──────►│ 192.168.56.11  │     │     │
│  │  │                │        │                │     │     │
│  │  │ Servicios:     │        │ Servicios:     │     │     │
│  │  │ - Nginx :80    │        │ - Prometheus   │     │     │
│  │  │ - Node Export. │        │   :9090        │     │     │
│  │  │   :9100        │        │ - Grafana      │     │     │
│  │  │                │        │   :3000        │     │     │
│  │  │ Recursos:      │        │                │     │     │
│  │  │ - RAM: 1GB     │        │ Recursos:      │     │     │
│  │  │ - CPU: 2 cores │        │ - RAM: 2GB     │     │     │
│  │  │                │        │ - CPU: 2 cores │     │     │
│  │  └────────────────┘        └────────────────┘     │     │
│  │         │                           │              │     │
│  │    Port Forward              Port Forwards         │     │
│  │    8080→80                   9091→9090            │     │
│  │                              3001→3000            │     │
│  └────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────┘
```

### Componentes del Sistema

**Máquina Virtual 1: webserver**
- IP: 192.168.56.10
- Sistema Operativo: Ubuntu 22.04 LTS
- RAM: 1024 MB
- CPUs: 2 cores
- Servicios:
  - Nginx (Puerto 80) - Servidor web HTTP
  - Node Exporter (Puerto 9100) - Exportador de métricas

**Máquina Virtual 2: monitoring**
- IP: 192.168.56.11
- Sistema Operativo: Ubuntu 22.04 LTS
- RAM: 2048 MB
- CPUs: 2 cores
- Servicios:
  - Prometheus (Puerto 9090) - Sistema de monitoreo
  - Grafana (Puerto 3000) - Visualización de métricas

---

## Requisitos Previos

### Software Necesario

| Software | Versión Mínima | Propósito |
|----------|----------------|-----------|
| Vagrant | 2.2.x | Gestión de máquinas virtuales |
| VirtualBox | 6.x | Motor de virtualización |
| Ansible | 2.9.x | Automatización de configuración |
| Git | 2.x | Control de versiones |
| Apache JMeter | 5.x | Pruebas de carga |
| Java | 8+ | Runtime para JMeter |

### Recursos de Hardware

- RAM: Mínimo 4GB libres (8GB recomendado)
- CPU: 2 cores físicos (4 recomendado)
- Disco: 20GB de espacio libre
- Red: Conexión a Internet para descargas iniciales

---

## Instalación

### 1. Clonar el Repositorio

```bash
git clone https://github.com/tu-usuario/proyecto-dataexplorer.git
cd proyecto-dataexplorer
```

### 2. Verificar Requisitos

```bash
# Verificar instalaciones
vagrant --version
VBoxManage --version
ansible --version
```

### 3. Levantar la Infraestructura

```bash
# Iniciar y provisionar las máquinas virtuales
vagrant up

# Nota: Primera ejecución toma 5-10 minutos
```

### 4. Verificar Estado de las VMs

```bash
# Verificar que las VMs estén corriendo
vagrant status

# Salida esperada:
# webserver     running (virtualbox)
# monitoring    running (virtualbox)
```

---

## Uso

### Acceso a los Servicios

| Servicio | URL | Credenciales | Descripción |
|----------|-----|--------------|-------------|
| Servidor Web | http://localhost:8080 | - | Página principal del proyecto |
| Prometheus | http://localhost:9091 | - | Interfaz de Prometheus |
| Prometheus Targets | http://localhost:9091/targets | - | Estado de targets monitoreados |
| Grafana | http://localhost:3001 | admin / admin | Dashboards de visualización |

### Comandos de Vagrant

```bash
# Iniciar las máquinas virtuales
vagrant up

# Detener las máquinas virtuales
vagrant halt

# Reiniciar las máquinas virtuales
vagrant reload

# Conectarse por SSH a webserver
vagrant ssh webserver

# Conectarse por SSH a monitoring
vagrant ssh monitoring

# Reprovisionar (aplicar cambios de Ansible)
vagrant provision

# Destruir las máquinas virtuales
vagrant destroy -f

# Ver estado de todas las VMs
vagrant global-status
```

### Verificación de Servicios

#### En webserver

```bash
vagrant ssh webserver

# Verificar Nginx
sudo systemctl status nginx

# Verificar Node Exporter
sudo systemctl status node_exporter

# Ver logs de Nginx
sudo tail -f /var/log/nginx/access.log

# Salir de la VM
exit
```

#### En monitoring

```bash
vagrant ssh monitoring

# Verificar Prometheus
sudo systemctl status prometheus

# Verificar Grafana
sudo systemctl status grafana-server

# Ver logs de Prometheus
sudo journalctl -u prometheus -n 50 --no-pager

# Salir de la VM
exit
```

---

## Pruebas de Carga

### Configuración de Apache JMeter

#### Instalación

1. Descargar Apache JMeter desde: https://jmeter.apache.org/download_jmeter.cgi
2. Extraer el archivo en el directorio deseado
3. Asegurarse de tener Java 8 o superior instalado

#### Ejecutar JMeter

**Windows:**
```bash
cd apache-jmeter-x.x\bin
jmeter.bat
```

**Linux/macOS:**
```bash
cd apache-jmeter-x.x/bin
./jmeter
```

### Configuración del Test Plan

El test plan está incluido en `jmeter/prueba_carga_nginx.jmx`

**Parámetros configurados:**
- Number of Threads (usuarios): 50
- Ramp-up Period: 10 segundos
- Loop Count: 100 iteraciones
- Total de Requests: 5,000

**Estructura del Test:**
```
Test Plan
└── Thread Group
    ├── HTTP Request
    │   ├── Protocol: http
    │   ├── Server: localhost
    │   ├── Port: 8080
    │   └── Path: /
    ├── Summary Report
    ├── View Results Tree
    └── Aggregate Report
```

### Ejecutar Prueba de Carga

1. Abrir JMeter
2. File → Open → Seleccionar `jmeter/prueba_carga_nginx.jmx`
3. Abrir Grafana en navegador: http://localhost:3001
4. Ir al dashboard "Node Exporter Full"
5. Configurar Time range: "Last 15 minutes"
6. Configurar Refresh: 5 segundos
7. En JMeter, click en el botón Start (play verde)
8. Observar métricas en tiempo real en Grafana

### Monitoreo Durante la Prueba

Métricas observables en Grafana durante la ejecución:

- CPU Usage: Incremento de 2-5% a 30-40%
- Memory Usage: Aumento gradual de consumo
- Network Traffic: Incremento significativo en bytes recibidos
- System Load: Aumento del load average
- Active Connections: Picos de conexiones simultáneas
- Disk I/O: Actividad de lectura/escritura

---

## Resultados

### Métricas de Rendimiento Obtenidas

#### Resultados de JMeter

| Métrica | Valor | Evaluación |
|---------|-------|------------|
| Total Samples | 5,000 | Completado exitosamente |
| Average Response Time | 5 ms | Excelente rendimiento |
| Min Response Time | 1 ms | Óptimo |
| Max Response Time | 23 ms | Muy estable |
| Standard Deviation | 2.40 ms | Baja variabilidad |
| Error Rate | 0.00% | Sin errores |
| Throughput | 491.6 req/s | Alto rendimiento |
| Data Received | 12,627.33 KB/s | Aproximadamente 12.3 MB/s |
| Data Sent | 57.13 KB/s | Tráfico eficiente |

#### Uso de Recursos del Sistema

| Recurso | Estado Normal | Durante Carga | Pico Máximo |
|---------|---------------|---------------|-------------|
| CPU Usage | 2-5% | 25-35% | 40% |
| Memory Usage | 180 MB | 220 MB | 250 MB |
| Network RX | 2 KB/s | 10-12 MB/s | 15 MB/s |
| Network TX | 1 KB/s | 50 KB/s | 60 KB/s |
| Load Average (1m) | 0.05 | 0.70-0.90 | 1.20 |
| Active Connections | 1-2 | 50-70 | 85 |

### Análisis de Resultados

**Puntos Destacados:**

1. **Estabilidad Excepcional:** 0% de errores en 5,000 requests demuestra robustez del sistema
2. **Latencia Ultra-baja:** Tiempo promedio de 5ms es excelente para un servidor virtualizado
3. **Alto Throughput:** 491.6 req/s equivale a aproximadamente 42.5 millones de requests por día
4. **Uso Eficiente de Recursos:** CPU nunca superó 40% bajo carga extrema
5. **Consistencia:** Desviación estándar baja indica comportamiento predecible

**Capacidad Estimada:**

Con base en los resultados obtenidos:
- Usuarios concurrentes sostenibles: 200-300
- Requests diarios proyectados: 40-45 millones
- Uptime estimado: 99.9%

---

## Estructura del Proyecto

```
proyecto-dataexplorer/
├── Vagrantfile                         # Configuración de máquinas virtuales
├── ansible/
│   ├── playbook.yml                   # Playbook principal de Ansible
│   ├── inventory.ini                  # Inventario de hosts
│   └── roles/
│       ├── nginx/
│       │   ├── tasks/
│       │   │   └── main.yml          # Tareas de instalación de Nginx
│       │   └── templates/
│       │       └── index.html.j2     # Template de página web
│       ├── node_exporter/
│       │   └── tasks/
│       │       └── main.yml          # Tareas de Node Exporter
│       ├── prometheus/
│       │   ├── tasks/
│       │   │   └── main.yml          # Tareas de Prometheus
│       │   └── templates/
│       │       └── prometheus.yml.j2 # Configuración de Prometheus
│       └── grafana/
│           └── tasks/
│               └── main.yml          # Tareas de Grafana
├── screenshots/                        # Capturas de pantalla del proyecto
│   ├── 01-pagina-web.png
│   ├── 02-prometheus-targets.png
│   ├── 03-grafana-dashboard-normal.png
│   ├── 04-jmeter-config.png
│   ├── 05-grafana-durante-carga.png
│   ├── 06-jmeter-results.png
│   └── 07-grafana-despues-carga.png
├── jmeter/
│   └── prueba_carga_nginx.jmx         # Test plan de JMeter
├── docs/
│   └── informe-proyecto.pdf           # Documentación técnica completa
├── README.md                           # Este archivo
└── .gitignore                          # Archivos ignorados por Git
```

---

## Troubleshooting

### Problema: Las VMs no inician

**Síntoma:** Error al ejecutar `vagrant up`

**Solución:**
```bash
# Verificar instalación de VirtualBox
VBoxManage --version

# Limpiar estado de Vagrant
vagrant global-status --prune

# Destruir y recrear VMs
vagrant destroy -f
vagrant up
```

### Problema: Prometheus no muestra targets

**Síntoma:** Targets aparecen como "DOWN" o vacíos en http://localhost:9091/targets

**Solución:**
```bash
# Conectarse a la VM monitoring
vagrant ssh monitoring

# Verificar configuración de Prometheus
promtool check config /etc/prometheus/prometheus.yml

# Ver logs de Prometheus
sudo journalctl -u prometheus -n 100 --no-pager

# Reiniciar Prometheus
sudo systemctl restart prometheus

# Verificar conectividad con webserver
ping -c 3 192.168.56.10
curl http://192.168.56.10:9100/metrics

exit
```

### Problema: Grafana no muestra datos

**Síntoma:** Dashboards muestran "N/A" o "No data"

**Solución:**

1. Verificar Data Source en Grafana:
   - Ir a: http://localhost:3001
   - Menu → Connections → Data sources → Prometheus
   - Verificar URL: `http://localhost:9090`
   - Click "Save & Test"
   - Debe mostrar: "Successfully queried the Prometheus API"

2. Verificar que Prometheus tenga datos:
   - Ir a: http://localhost:9091/graph
   - Query: `up`
   - Click "Execute"
   - Debe mostrar targets con valor 1

3. Ajustar Time Range:
   - En el dashboard, cambiar a "Last 30 minutes"
   - Configurar Refresh: 10 segundos

### Problema: Port forwarding no funciona

**Síntoma:** No se puede acceder a servicios desde el host

**Solución:**
```bash
# Verificar puertos en uso (Windows)
netstat -ano | findstr "8080"
netstat -ano | findstr "9091"
netstat -ano | findstr "3001"

# Si los puertos están ocupados, modificar Vagrantfile
# Cambiar los puertos de host a valores libres

# Recargar configuración
vagrant reload
```

### Problema: Ansible falla durante provisionamiento

**Síntoma:** Errores durante `vagrant up` o `vagrant provision`

**Solución:**
```bash
# Verificar sintaxis de playbooks
ansible-playbook ansible/playbook.yml --syntax-check

# Ejecutar provisionamiento con verbose
vagrant provision --debug

# Reprovisionar VM específica
vagrant provision webserver
vagrant provision monitoring
```

---

## Contribuidores

Este proyecto fue desarrollado como parte del curso de Sistemas Operativos por:

- Santiago Gómez
- Nicolás Rojas
- Juan Fernando Salazar

**Institución:** Universidad [Nombre de la Institución]  
**Asignatura:** Sistemas Operativos  
**Período:** Noviembre 2025

---

## Referencias

### Documentación Oficial

- Vagrant Documentation: https://www.vagrantup.com/docs
- Ansible Documentation: https://docs.ansible.com/
- Prometheus Documentation: https://prometheus.io/docs/
- Grafana Documentation: https://grafana.com/docs/
- Nginx Documentation: https://nginx.org/en/docs/
- Node Exporter: https://github.com/prometheus/node_exporter
- Apache JMeter: https://jmeter.apache.org/usermanual/

### Recursos Adicionales

- Infrastructure as Code Best Practices: https://www.hashicorp.com/resources/what-is-infrastructure-as-code
- Prometheus Best Practices: https://prometheus.io/docs/practices/naming/
- Grafana Dashboard Design: https://grafana.com/docs/grafana/latest/dashboards/
- Linux System Administration: https://www.redhat.com/sysadmin/

---

## Licencia

Este proyecto fue desarrollado con fines educativos como parte del curso de Sistemas Operativos. El código está disponible bajo la Licencia MIT para uso académico y de aprendizaje.

---

Desarrollado para el curso de Sistemas Operativos - Noviembre 2025