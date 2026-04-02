# 🚀 Wiki Oficial: VideoNator PRO

Te damos la bienvenida a la base de conocimiento de **VideoNator PRO**. Con este software podrás automatizar por completo la creación y publicación de contenido en tu canal de YouTube.

---

## 1. Pasos iniciales y puesta en marcha
La aplicación está contenida en un único ejecutable llamado `VideoSystem.exe`. Olvídate de instalar dependencias adicionales como Python o FFmpeg.

* **Aviso de Windows al abrir**: Es posible que el sistema operativo lance una advertencia de seguridad la primera vez. Para continuar, presiona **"Más información"** y seguidamente **"Ejecutar de todas formas"**.
* **Archivos fundamentales**:
    * `VideoSystem.exe`: Es el núcleo de la herramienta.
    * `client_secrets.json`: Solo se precisa si tienes pensado automatizar las subidas a YouTube.

## 2. Organización de directorios
Una vez arranques la aplicación, se generarán los directorios base de forma automática en la misma ubicación del ejecutable.

### Estructura dentro de `videos/`
Por cada carpeta secundaria que crees aquí, se procesará un clip distinto:
* **Pista de audio (`audio.mp3`)**: Es un requisito obligatorio. El texto de este archivo definirá el título final en la plataforma.
* **Archivos visuales (Fondo)**: Se admiten formatos `.mp4`, `.jpg` y `.png`. Al usar varios elementos, la herramienta los combinará de manera aleatoria.
* **Imagen en miniatura**: Si añades un archivo nombrado `portada.jpg` o `thumbnail.png`, el sistema lo tomará como la miniatura personalizada.

## 3. Configuración visual y transiciones
### Resoluciones disponibles
| Formato | Tamaño | Ideal para |
| :--- | :--- | :--- |
| **Full HD** | 1920x1080 | Contenido tradicional, música, videoblogs |
| **HD** | 1280x720 | Ahorrar espacio de almacenamiento |
| **4K** | 3840x2160 | Máxima fidelidad visual (requiere más tiempo) |
| **Vertical** | 1080x1920 | Formatos cortos: Reels, TikTok, Shorts |

* **Uso de Tarjeta Gráfica (GPU)**: Habilita esta función si dispones de hardware AMD o NVIDIA para acelerar drásticamente los tiempos de renderizado.
* **Secuencia de Introducción**: Es posible utilizar un vídeo corto (MP4) o una imagen (PNG con transparencia). Mientras se muestra esta intro, el fondo principal aplicará un efecto de desenfoque.

## 4. Conexión con YouTube (API Data v3)
Para que el sistema publique por ti, es obligatorio configurar un archivo de credenciales.

1. **Entorno Cloud**: Dirígete a [console.cloud.google.com](https://console.cloud.google.com) y crea un proyecto nuevo.
2. **Activación**: Busca y habilita la librería **YouTube Data API v3**.
3. **Consentimiento OAuth**: Marca la opción **Externo** y registra tu correo electrónico en el apartado de "Usuarios de prueba".
4. **Generación de claves**: Crea unas credenciales de tipo "ID de cliente de OAuth" (selecciona Aplicación de escritorio) y guarda el archivo JSON resultante.
5. **Vinculación**: Durante la primera ejecución, se abrirá tu navegador web para que concedas los permisos necesarios.

## 5. Creación de Portadas
Si no aportas una imagen propia, el software puede extraer un frame del fondo para crear la miniatura.
* **Tipografía**: Ajusta el tipo de letra, el tamaño (entre 30 y 200 píxeles), las sombras y los colores.
* **Alineación**: Selecciona en qué parte de la cuadrícula (3x3) deseas colocar el texto.
* **Capas adicionales**: Tienes la opción de superponer hasta tres imágenes PNG (como logotipos o marcos decorativos).

## 6. Proceso de Renderizado
Dirígete a la sección **GENERAR** y presiona **INICIAR**. La herramienta irá procesando todas las carpetas siguiendo el orden del alfabeto.

* **Tiempos estimados**: Una pista de unos cuatro minutos tardará entre 3 y 6 minutos si usas la GPU. Si dependes del procesador (CPU), tomará entre 8 y 15 minutos.
* **Fases del sistema**: Podrás monitorizar el estado ("Procesando", "Codificando", "Subiendo a YouTube", etc.).

---
### 🆘 Ayuda y Contacto
Si te encuentras con algún obstáculo, te invitamos a nuestro servidor de Discord o a visitar la web oficial para recibir asistencia.

[Documentación adaptada - VideoNator PRO v1.0.2026]

