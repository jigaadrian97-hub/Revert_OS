REVERT OS 1.0 — NEON EDITION
Kit inicial de construcción (no es todavía una ISO).

DISEÑO
- Inspiración visual: la imagen de referencia proporcionada.
- Escritorio: KDE Plasma.
- Estilo previsto: azul marino, cian, morado y efecto cristal.
- Idioma previsto: español.
- Arquitectura: amd64 (PC de 64 bits).

IMPORTANTE
Este ZIP contiene la configuración inicial para construir una imagen Live/instalable
basada en Debian. No contiene el sistema Linux completo ni una ISO ya compilada.
No se ha compilado ni probado en un Lenovo B50-30.

REQUISITOS PARA CONSTRUIR
- Un PC con Debian o Ubuntu de 64 bits.
- Conexión a Internet.
- Espacio libre recomendado: 25 GB o más.
- Herramientas: live-build, debootstrap, xorriso y squashfs-tools.

CONSTRUCCIÓN (en Debian/Ubuntu)
1. Extrae este ZIP en una carpeta llamada REVERT_OS_1.0_BUILD_KIT.
2. Abre una terminal dentro de esa carpeta.
3. Instala las herramientas:
   sudo apt update
   sudo apt install live-build debootstrap xorriso squashfs-tools
4. Ejecuta:
   chmod +x auto/config
   sudo lb config
   sudo lb build
5. Si termina correctamente, busca el archivo .iso generado en esa carpeta.

NOTAS
- La primera compilación descarga muchos paquetes y puede tardar bastante.
- La ISO resultante debe probarse primero en una máquina virtual o en un equipo
  que no contenga datos importantes.
- No instales ni reparticiones discos hasta verificar que arranca correctamente.
- La imagen de referencia está incluida como guía visual; todavía no se ha aplicado
  automáticamente como fondo del escritorio.
