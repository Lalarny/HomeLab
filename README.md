# HomeLab
## Proyecto - Servidor personal

Servidor casero armado con hardware reutilizado, usando como base una PC vieja de punto de venta que ya no se usaba. Lo hice para aprender y practicar administración de servidores Linux, redes y seguridad en un entorno real, y para tener mis propios servicios en casa.

## Hardware

- **Procesador:** AMD Athlon 3000G
- **Tarjeta madre:** ASUS Prime A320M-K
- **RAM:** 8 GB
- **Tarjeta de video:** NVIDIA GTX 1050 Ti
- **Almacenamiento:** disco de 240 GB para el sistema + disco de 2 TB para datos
- **Fuente de poder:** Game Factor 400 W
<img src="servidor.png" alt="Servidor por dentro" width="400">

## Software

- **Sistema operativo:** Debian 13 (Trixie), sin entorno gráfico (solo terminal)
- **Administración:** remota por SSH desde una laptop con Linux y desde una PC con Windows
<img src="fastfetch.png" alt="fastfetch del server" width="400">

## Lo que he hecho

- [x] Armar el servidor con piezas reutilizadas y de sobra
- [x] Diagnosticar y revivir la tarjeta madre (ver "Lo que aprendí")
- [x] Instalar Debian sin entorno gráfico
- [x] Configurar SSH para administrarlo de forma remota
- [x] Particionar y montar un disco de 2 TB (ext4) para guardar datos

## Próximos pasos

- [ ] Servidor multimedia
- [ ] Respaldos automáticos de mis equipos
- [ ] Bloqueo de anuncios a nivel de red
- [ ] Segmentar la red con VLANs
- [ ] Apagado seguro cuando se vaya la luz (no-break)
- [ ] Agregar un disco NAS de 8 TB

## Lo que aprendí

**La tarjeta madre que "no servía":** la ASUS Prime A320M-K antes estaba en mi PC principal con un Ryzen 7 5800X. Al pasarla al servidor con otro procesador (Athlon 3000G) y otra RAM, no daba video y parecía muerta. El problema era que la BIOS seguía guardando la configuración del equipo anterior (procesador y memoria), y esa configuración no funcionaba con las piezas nuevas. Al limpiar la CMOS (puenteando los pines CLRTC), la BIOS regresó a su configuración de fábrica, detectó el hardware nuevo y la tarjeta volvió a funcionar. Me ahorré comprar una tarjeta nueva y aprendí a diagnosticar antes de dar una pieza por perdida.

**Servidor sin interfaz gráfica:** decidí instalar Debian solo con terminal para que el servidor use menos recursos y para obligarme a aprender a administrarlo desde la línea de comandos.
