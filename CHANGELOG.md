# Changelog

Todos los cambios notables de este proyecto se documentan en este archivo.
Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/);
versiones según [SemVer](https://semver.org/lang/es/).

## [2027-A.0] - 2026-12-02

### Agregado

- **complejidad**: ajuste a + b·N^k con todos los tamaños, gráfico y origen declarado de la medición (QoL #369, #375) (`27d4ff8`)

### Cambiado

- **cli**: tomar el contrato de línea de comandos y los textos en español de yutani (N-ECO-14) (`4f4e404`)

### Corregido

- **cache**: correr Cachegrind sin debuginfod (`51b40c4`)
- **mensajes**: lazo y tiempo límite en lugar de bucle y timeout (`b2a0c72`)

### Documentación

- **readme**: actualizar información de contacto (`be5bd61`)
- **readme**: códigos de salida y salida JSON en la referencia generada (N-ECO-09) (`f413a1a`)
- **manual**: instalar desde git y no desde la ruta local del docente (N-ECO-21) (`68957ce`)
- **readme**: referencia generada de requisitos por sistema y comandos (N-ECO-09) (`73ad823`)

### Mantenimiento

- **deps**: actualizar pines de dependencias con yutani en INGCOM-UNRN (`f80905f`)
- **workflows**: actualizar actions a versiones con Node.js 24 (`2ded036`)
- **deps**: actualizar pin de yutani a 6e42d7ab (`06bba8b`)
- **deps**: apuntar yutani a INGCOM-UNRN (`18b13e6`)
- **mypy**: tipos del paquete sin errores y exigidos en el CI (`6af9122`)
- **ruff**: reglas B (bugbear, sin B008) corregidas y exigidas en el CI (`229f155`)
- **deps**: sube yutani a cf49348 (problemas de YAML en español) y alinea fijaciones (`397c676`)
- **deps**: subir yutani a 31f79c9 y las herramientas de las que depende (`bad1980`)
- **deps**: subir nostromo a 6469841 (N-NOSTROMO-01, N-ECO-10) (`e9b9292`)
- **deps**: subir yutani a 4b99a42 (N-ECO-14) (`f978923`)
- **deps**: declarar nostromo y daedalus como extras en lugar de importarlos de carpetas hermanas (N-ECO-01) (`fd5377a`)

## [Sin publicar]

### Corregido

- **profile**: Cachegrind ya no consulta debuginfod. Con `DEBUGINFOD_URLS` configurado (Fedora lo trae) y sin red, valgrind tardaba minutos buscando los símbolos de cada binario nuevo: la medición agotaba el tiempo límite y las instrucciones y la caché salían «no medidas».

## [0.2.0] - 2026-09-28

Primera versión con registro de cambios; lo anterior está en el historial de git.

### Agregado

- **cli**: cumplir el contrato de línea de comandos de LINEAMIENTOS §3.2 (N-ECO-04) (`47c9e15`)

### Documentación

- agregar el texto de la licencia GPL-3.0-or-later que declara pyproject (N-ECO-06) (`44fbbfd`)
- incorporar manual de uso integral y referencia tecnica (ferro) (`e27cc8f`)

### Mantenimiento

- **calidad**: verificar errores de Python y dependencias vulnerables (N-ECO-08, N-ECO-13) (`b70ecc8`)
