# Mosaico

[English](README.md) · **Español**

**Convierte tu tableta Android en un PC completo.**

**[Descargar para Android](../../releases)** · [Web](https://mosaicodesktop.app/) · [Avisar de un fallo](../../issues)

[![Última versión](https://img.shields.io/github/v/release/ezradesign/Mosaico-apk?include_prereleases&label=versi%C3%B3n)](../../releases)
![Android 10 o superior](https://img.shields.io/badge/Android-10%2B-3DDC84)
![Sin anuncios ni rastreo](https://img.shields.io/badge/sin%20anuncios-ni%20rastreo-0F5FC4)
![Funciona sin conexión](https://img.shields.io/badge/funciona-sin%20conexi%C3%B3n-555)

![GIMP, LibreOffice Writer y el Explorador abiertos en ventanas en el escritorio de Mosaico](capturas/es/escritorio.webp)

Mosaico es un entorno de escritorio como el de un PC que funciona encima de Android, sin sustituirlo.
Tienes escritorio, barra de tareas, menú Inicio y ventanas de verdad, que se mueven, se acoplan y se maximizan.
Trae Explorador de archivos, Administrador de tareas, Configuración y muchas apps propias. Las **apps de
Android**, las **apps de Linux** y los **programas de Windows (.exe)** se abren a la vez, cada uno en su ventana
y en la misma barra de tareas.

Pensado para usarse con los dedos, aunque el teclado y el ratón también funcionan. No hace falta root ni un PC.

## Qué incluye

- **Escritorio y barra de tareas**: Inicio con búsqueda, bandeja, centro de notificaciones, calendario con eventos y
  recordatorios, notas adhesivas y escritorios virtuales.
- **Ventanas de verdad** para cualquier app de Android. Se mueven con el dedo, se ajustan a mitades y cuartos,
  se maximizan y se minimizan. Puedes abrir varias ventanas de la misma app y verlas todas en la Vista de tareas.
- **Configuración rápida**: Wi‑Fi, Bluetooth, modo avión, ahorro, luz nocturna y volumen por app.
- **Apps propias**: Explorador (pestañas, carpetas de red, zip/7z/rar), Bloc de notas, Fotos con editor, Dibujo,
  Reloj, Reproductor, visor de documentos y PDF, Calculadora, Recortes, grabación de pantalla, Administrador
  de tareas, Terminal y Tienda.
- **Programas de Windows**: toca dos veces un `.exe`, `.msi` o `.bat` y se abre en una ventana. La primera vez,
  Mosaico prepara [Mosaico Engine](#mosaico-engine) y todo lo demás que hace falta, con una barra de progreso. Los que
  llevan instalador (`setup.exe`) también funcionan, con su acceso en Inicio.
- **Linux**: Debian con escritorio, terminal y sus apps en ventanas, como WSL en Windows.
- **Copiar y pegar** texto, imágenes y archivos entre Android, Linux y Windows.
- **Controles táctiles**: mando y teclas en pantalla para los programas de Linux y Windows, y cuatro tamaños de botones.
- **Estado y arreglos en un sitio**: Configuración › Mosaico te dice si todo funciona. Si Android apaga algo,
  te lo muestra con un botón para arreglarlo. «Reparar Mosaico» arregla lo que puede, y pregunta antes de borrar o
  cerrar nada.
- **Actualizaciones**: Mosaico te avisa cuando hay una versión nueva, y con un toque se actualiza junto con
  Mosaico Engine. Si lo prefieres, puede instalarlas sola al apagar la pantalla.

| Programas de Linux y Windows a la vez | Explorador de archivos |
|---|---|
| ![GIMP de Linux y Notepad++ de Windows, cada uno en su ventana](capturas/es/ventanas.webp) | ![Explorador con varios archivos seleccionados](capturas/es/archivos.webp) |
| **Tienda** | **Personalización** |
| ![Tienda de Mosaico con programas gratuitos](capturas/es/tienda.webp) | ![Configuración con los fondos animados](capturas/es/ajustes.webp) |

## Mosaico Engine

La parte de Mosaico que abre programas de Linux y Windows.

- **Solo tienes que descargar Mosaico.** Cuando preparas esos programas, Mosaico instala Mosaico Engine y puede que
  Android te pida confirmarlo. Las apps de Android no lo necesitan.
- **Se apoya en proyectos libres de otras personas**, como Debian, Wine, Hangover, Box64, FEX y PRoot. Están en la
  [lista de abajo](#software-de-terceros), con sus licencias.
- **`MosaicoEngine.apk`: no hace falta descargarlo, Mosaico lo instala solo.** Está en este repositorio para que
  Mosaico lo encuentre, y solo te servirá si actualizas una tableta sin internet. `MosaicoLinux.apk` es el mismo archivo
  con su nombre de antes, para las versiones anteriores.

## Precio: prueba gratis y pago único

- **14 días de prueba con todo**, sin registrarte y sin tarjeta.
- **Mosaico Pro: 9,99 €**, un solo pago por tableta, IVA incluido y sin suscripción. Cada licencia vale para la versión
  mayor actual. La [página de compra](https://mosaicodesktop.app/comprar/) indica si la venta está abierta.
- **Gratis para siempre (modo básico)**: después de la prueba, sin licencia, sigues teniendo el escritorio,
  la barra de tareas, las apps de Android a pantalla completa, tus archivos y Configuración. Es como Windows
  sin activar: nada se borra.
- **La licencia se comprueba sin conexión.** Internet solo hace falta una vez, para comprarla o canjear un
  código. Después funciona siempre, aunque no tengas red.

Pro añade las ventanas, los escritorios virtuales, el ajuste de ventanas, Linux, los programas de Windows y la
Tienda. Todo se gestiona en Configuración › Mosaico › Activación.

## Privacidad

- Sin anuncios, sin analítica y sin cuenta.
- Mosaico no envía nada por su cuenta. Si algo falla, puedes mandar un informe: antes de enviarlo lo lees
  entero y decides. No lleva tu nombre ni identificadores del dispositivo.
- La licencia va ligada a un código de la tableta que no contiene datos personales.

## Cómo instalarlo

1. En la tableta, descarga **[Mosaico.apk](Mosaico.apk)** o la última versión de [Releases](../../releases).
2. Ábrelo y, si Android lo pide, permite instalar apps de este origen.
3. Abre Mosaico y sigue el asistente: con Android 11 o superior, «Activar todo automáticamente» pone
   casi todos los permisos por ti. Para este paso necesitas una Wi‑Fi.
   Después de reiniciar, las ventanas avanzadas vuelven cuando hay una.
   ¿No tienes Wi‑Fi o prefieres no usarla? Pulsa «Ahora no» en «Ventanas avanzadas» y Mosaico te ofrece ventanas más
   sencillas, sin Wi‑Fi. Suele hacer falta reiniciar una vez. En Android 10 se encienden desde Configuración › Mosaico,
   y en Android 12 y 17 no están disponibles.
4. Cuando Android pregunte qué pantalla de inicio usar, elige **Mosaico** y «Siempre».

**Requisitos:** una tableta con Android 10 o superior. En un teléfono se puede instalar, pero no está
pensado para él. Recomendado: Android 13 o superior y 6 GB de RAM. Los programas de Linux y Windows necesitan un
procesador ARM de 64 bits, que tienen casi todas las tabletas actuales.

**Espacio libre:** Linux y Windows ocupan unos 5,5 GB. Recomendamos tener al menos 8 GB libres, porque los programas que
instales ocupan aparte. Puedes instalar solo lo que necesites, y las apps de Android no necesitan nada de esto. En
nuestra tableta de pruebas, prepararlo llevó unos 7 minutos; depende de tu Wi‑Fi y de tu tableta.

**Idiomas:** español e inglés. Si tu tableta está en español, Mosaico también; en los demás idiomas sale en inglés.
Puedes cambiarlo en Configuración › Hora e idioma.

**¿Quieres dejar de usarlo?** Elige «Volver a Android» en el menú de encendido de Inicio o en Configuración › Sistema.
Se quitan la barra y las ventanas, Mosaico te ayuda a recuperar tu pantalla de inicio y no se borra nada. Desde ahí
también puedes desinstalarlo.

## En continua actualización

Mosaico sigue cambiando, y la app te avisa de cada versión nueva (Configuración › Actualizaciones).
Novedades de esta beta:

- Una sola app: Mosaico Engine ya no sale con su propio icono.
- Joystick más suave en los juegos, y mando de Xbox para los que lo admiten.
- El botón derecho y la rueda del ratón funcionan como deben en los programas de Linux y Windows.
- La instalación sigue donde estaba si la dejas a medias.

## Límites conocidos

- Está probado en una tableta real, una Blackview Tab 16 Pro con Android 14, y en emuladores de Android 10 a 17. En
  otras marcas puede comportarse de otra forma.
- No todos los programas de Windows funcionan, y el primero que abres tarda más. La Tienda te dice cómo fue cada uno.
- En Android 12 las apps se abren a pantalla completa, porque esa versión no trae ventanas libres. Android 12L sí.
- En Android 17, después de reiniciar, las ventanas salen sin título hasta que vuelven las ventanas avanzadas.
- En Android 11 el teclado puede verse cortado si una app se abrió a pantalla completa y pasó a ventana. Maximízala para
  verlo entero.

## Seguridad

- Todas las versiones van firmadas por Mosaico, y Android rechaza cualquier actualización que no lleve esa
  firma.
- Antes de instalar una descarga, el actualizador comprueba que es Mosaico y que lleva su firma.
- Instala Mosaico solo desde este repositorio o desde la propia app.

## Soporte

¿Algo no funciona? En Mosaico, abre Configuración › Mosaico › **Informar de un problema**. También puedes
abrir una incidencia en este repositorio.

¿Dudas, ideas o quieres contar cómo va Mosaico en tu tableta? Pásate por [Discussions](../../discussions).

Si Mosaico te sirve, una estrella en esta página ayuda a que otras personas lo encuentren.

## Aviso legal

© 2026 ezradesign. Todos los derechos reservados. Mosaico es software propietario. Este repositorio solo
publica el APK compilado, las notas de versión y estas capturas. No se permite copiar, modificar,
redistribuir ni descompilar la app sin permiso por escrito, salvo en lo que permitan la ley o las licencias
de los componentes de código abierto de la lista de abajo. Por ejemplo, la LGPL te deja modificar libVLC para tu
propio uso y aplicar ingeniería inversa a la app para depurar esos cambios.

Mosaico es un proyecto independiente y **no está afiliado a Microsoft, ni patrocinado ni respaldado por
ella**. Windows es una marca registrada de Microsoft Corporation. Android es una marca de Google LLC.

## Software de terceros

Mosaico incluye estas bibliotecas de código abierto. Los textos completos están en la app, en
Configuración › Mosaico › Avisos de licencia de terceros.

| Componente | Licencia |
|---|---|
| Fluent UI System Icons (Microsoft) | MIT |
| AndroidHiddenApiBypass (LSPosed) | Apache 2.0 |
| libadb-android (Muntashir Al-Islam) | Apache 2.0 |
| SPAKE2 para Android (Muntashir Al-Islam) | LGPL 3.0 |
| SMBJ | Apache 2.0 |
| Apache Commons Compress, IO, Codec y Lang | Apache 2.0 |
| XZ for Java | Dominio público |
| junrar | Licencia UnRAR |
| Bouncy Castle | MIT |
| virglrenderer y libepoxy (en Mosaico Engine) | MIT |
| libVLC para Android (VideoLAN) | LGPL 2.1 o posterior |
| Biblioteca estándar de Kotlin (JetBrains) | Apache 2.0 |

Mosaico **no incluye** estos programas, que son de sus autores. Los descarga aparte, de donde ellos los publican, al
preparar Linux y Windows o cuando los pides. Cada uno se rige por su propia licencia:

| Programa | Licencia |
|---|---|
| Wine y Hangover | LGPL 2.1 |
| Box64 y FEX | MIT |
| Mesa y Turnip | MIT |
| proot y proot-distro | GPL |
| Debian y sus paquetes | Varias (libres) |
| Termux y Termux:X11 (opcional) | GPLv3 |
| Winlator (opcional) | LGPL 2.1 |
