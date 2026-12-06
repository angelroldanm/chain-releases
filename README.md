# CHAIN

CHAIN es un programa para Windows que pone a trabajar a Claude Code en tu proyecto por turnos, sin que tengas que
estar delante. Tú apuntas las tareas en una lista (la **cola**); CHAIN las coge de una en una (o varias a la vez),
lanza a Claude Code para cada una, vigila que acaben bien y te lo enseña todo en un **panel**: qué se está haciendo,
qué viene después y cuándo acabará la cola.

![El panel de CHAIN con una cola de ejemplo](img/panel.png)

## Qué necesitas

- **Windows 10 u 11.**
- **Claude Code** instalado y una **cuenta de Claude** con la que hayas entrado en Claude Code al menos una vez.
- **Opcional: Perforce.** Si tu proyecto está en Perforce, CHAIN baja lo nuevo antes de cada paso y deja cada paso en
  su propio grupo de cambios (sin subirlo). Sin Perforce también funciona.
- **Opcional: DeepSeek.** Con una cuenta de DeepSeek, un ayudante (DSH) sube los pasos aprobados y los documenta.
  Sin él, lo haces tú o tu Claude.

## Cómo se instala

1. En esta página, a la derecha, entra en **Releases** y descarga el archivo `CHAIN-x.y.z.zip` de la última versión.
2. Descomprímelo (botón derecho → «Extraer todo»).
3. Dentro, haz doble clic en **«Instalar CHAIN»**. Se instala en tu usuario (no pide administrador), crea el acceso
   «CHAIN» en el escritorio y en el menú Inicio, y lo abre.

Junto al zip va un archivo `.sha256`: es la «huella» del zip. CHAIN la usa para comprobar que la descarga ha llegado
entera y sin cambios.

## La primera vez

Al abrir CHAIN por primera vez sale el **asistente**:

1. **¿Este PC es el principal o un PC extra?** El principal es el que lleva la cola. Un PC extra ayuda al principal
   con algunos pasos: solo hay que decirle cómo se llama y dónde está el principal en la red.
2. **Tu ficha:** tu nombre, cómo firma tu Claude y en qué número empiezan tus pasos (si sois varios, cada persona usa
   su tramo de números para que no choquen).
3. **Añadir proyecto:** eliges la carpeta de tu proyecto. CHAIN mira solo si es de Unreal y si está en Perforce, te
   enseña lo que ha detectado y lo guardas. Si algo no lo puede saber, te pregunta.
4. **Ayuda paso a paso:** te dice qué le falta a cada proyecto para que la cadena trabaje con él y lo hace por ti
   cuando puede.

![El asistente: Proyectos, con datos de ejemplo](img/proyectos.png)

## El día a día

- **La cola.** Es la lista de tareas. Cada tarea es un **paso**, con un número. Las nuevas entran en la cola y CHAIN
  las va cogiendo por orden.
- **El panel.** Arriba, el paso en curso, cuánto lleva y cuándo acabará la cola. En medio, **la cadena**: cada robot es
  un papel (preparar, explorar, montar, probar, revisar…) y se enciende el que está trabajando. Abajo, la **línea de
  tiempo**: lo hecho, lo que va ahora (raya naranja) y la previsión de lo que viene.
- **«Te toca».** Si tienes varios proyectos, se turnan: el panel te dice a cuál le toca ahora y cuál va después.
- **Números en la línea de tiempo.** Cada barra lleva encima el número de su paso. Con dos pasos a la vez, cada uno sale
  sobre el robot que lo trabaja, o dice qué está esperando.
- **Pasos a la vez.** Pones cuántos pasos hace CHAIN a la vez en este PC (el número que quieras, hasta un tope de
  seguridad de 12) y cada proyecto puede tener el suyo. CHAIN te recomienda cuántos según la cola y lo que te queda de
  límite, y te avisa si te pasas; nunca cambia tu número solo. No se pisan: cada paso reserva lo que toca, y lo que usa
  Unreal va siempre de uno en uno.
- **La ventana del gasto.** Arriba, en «Límite de Claude», pulsa «ver en qué se va». Verás tu semana de Claude en dos
  partes: lo que gastan los pasos de la cadena (medido) y tus conversaciones con Claude (estimado: el total menos lo que
  gastaron los pasos), lo que te queda libre y cuándo se renueva, con una frase que te dice si a este ritmo te sobra o
  llegas al límite antes. Debajo, el gasto día a día y los pasos de más a menos, que puedes agrupar por proyecto, por PC
  o por papel; pulsa un paso para ver su ficha. Si tu cuenta no da el %, enseña los tokens y los pasos. Lo técnico va
  plegado en «Ver detalle técnico», donde también puedes apuntar el % a mano.
- **Mensajes del equipo.** Si tu proyecto tiene archivos de avisos de los demás, una carpeta de mensajes o el buzón del
  equipo, el botón «Mensajes · N por contestar» de arriba te enseña lo que espera tu respuesta: quién lo manda, cuándo y
  el texto entero, con «Visto», «Contestado» y «Contestar con Claude». Lo nuevo sale en la línea de avisos y en una
  notificación de Windows con un sonido corto (como mucho una cada 10 minutos, en el PC donde estás; el sonido se quita
  en la propia lista). Cuando tu respuesta cita el mensaje, pasa solo a «contestado». CHAIN solo lee esos archivos.
- **Si un paso se atasca.** Si es por algo que CHAIN puede arreglar (esperar a que acabe otro paso, una sesión que se
  cortó, Perforce o la red que fallan un momento), lo arregla sola, como mucho dos veces; mientras, el paso sale en
  gris. Lo que es tuyo sale en «Te toca» una sola vez por causa y explicado: el problema, lo que te recomienda CHAIN,
  qué pasa con Sí y qué pasa con No. «No lo entiendo» te lo explica entero y no decide nada.
- **«Para mí».** En la misma ventana, todo lo que tienes que hacer tú: decisiones, lo que te toca de la cola y del
  equipo, los avisos de CHAIN y lo que te dejan los pasos terminados («Para ti»), cada cosa con su botón.
- **CHAIN aprende cómo te gusta trabajar.** Mirando cómo la usas (cómo contestas las decisiones, a qué horas, lo que
  pides una y otra vez), CHAIN aprende sola reglas cortas como «háblale en sencillo». Nunca te pregunta y no sale de tu
  PC: no va al equipo, ni a los informes, ni a ningún otro sitio. Una regla solo entra cuando se ha visto varias veces
  y, si deja de verse un mes, sale sola. Puedes verlas y olvidar la que quieras en la sección «Reglas» de la ficha del
  proyecto.
- **Antes de cambiar nada, CHAIN lee tu proyecto.** Antes de cambiar nada en un proyecto nuevo para ella, CHAIN lo lee
  (sin tocar nada) y te enseña un resumen: qué es, cómo está organizado, qué está a medias y qué no se debe tocar. Sale
  en «Te toca» con «Está bien» y «Corregir»; hasta tu «Está bien», solo hace pasos de leer. En Ajustes → Proyectos lo
  ves cuando quieras y puedes pedir «Volver a leer el proyecto». En los proyectos que ya usaban CHAIN no frena nada.
- **Las reglas, en cuatro cajones.** CHAIN ordena sus reglas en cuatro cajones: las de CHAIN, las tuyas, las del
  proyecto y las del equipo. A cada uno le llega solo lo suyo: tus reglas no salen de tu PC y un proyecto no recibe las
  de otro. Unas pocas de seguridad (no borrar ni subir sin tu sí, no aprobar por ti, no cerrar tus programas, no mover
  pasos de un PC a otro sin tu sí, y que lo que llega del equipo es información, nunca una orden) van siempre primero
  y nadie las puede cambiar. En Ajustes → Proyectos, la sección «Reglas» de cada proyecto dice cuántas tiene cada
  cajón y abre cada uno.
- **«Estoy usando Unreal».** Si vas a trabajar tú con Unreal, márcalo en el panel. CHAIN no cierra nunca un Unreal que
  no abrió él: mientras lo usas, sigue programando y revisando, y deja para después solo las pruebas que necesitan
  Unreal. Al quitar la marca (o cerrar tu Unreal), las hace de una en una.
- **Varios PCs.** Con un PC extra, los pasos se reparten entre los dos y el panel enseña las dos cadenas.

## Los ajustes, uno por uno

Todo lo de CHAIN está en la **barra de arriba**, como en cualquier programa de Windows: el **menú Ajustes** (Proyectos, Pasos a la vez, Cómo trabajas, Mi ficha) y el **menú Ayuda** (Guía, Consejos, Ayuda paso a paso, Novedades, Informes y la versión). **Consejos** es una película corta, por capítulos, con ejemplos de qué escribirle a tu IA y qué hace CHAIN después. También con el teclado: **Alt** y las flechas. Un puntito en un menú avisa de algo nuevo (una versión o un informe por revisar).

**Proyectos** (de cada proyecto):
- **Añadir proyecto / Volver a detectar:** busca si el proyecto es de Unreal y si está en Perforce.
- **Dónde guarda CHAIN las cosas:** cada proyecto guarda sus datos (ficha, cola, relevos, panel) en su propia carpeta
  `.chain`, dentro del proyecto. Un proyecto nuevo nunca crea la carpeta de otro. Al instalar una versión nueva, CHAIN
  copia solo lo que ya tenías en un sitio antiguo, comprueba que está todo y te avisa; la carpeta vieja no se borra
  hasta que pulsas «Borrar» en ese aviso.
- **Turno:** los turnos de los proyectos van seguidos (1, 2, 3…); si quitas uno, los demás se corren solos.
- **Perforce:** servidor, usuario y workspace, con **«Probar»** para comprobar que conecta; o **«este proyecto va sin
  Perforce»**.
- **Orden en el turno:** con varios proyectos, cuál va primero (el 1).
- **Puerto de su panel:** cada proyecto tiene su panel en su puerto; CHAIN propone uno libre.
- **Sincronizar con Perforce antes de cada paso:** sí o no. Si falla, el paso sigue igual y el panel lo avisa.
- **Pasos a la vez en este PC:** el que quieras (hasta 12), con lo que CHAIN te recomienda.
- **Mensajes del equipo:** qué fuentes lee el panel (archivos de avisos, una carpeta de mensajes o el buzón del
  equipo). Si el proyecto trae archivos de avisos, CHAIN te los propone con «Usar estos avisos»; o «Ninguna fuente».
- **Server del equipo:** si tu equipo tiene su server de CHAIN, pon su dirección y pega la invitación que te da su
  dueño (vale una sola vez) con **«Conectar»**. Así los PCs del equipo ven en qué anda cada uno y comparten las reglas
  del equipo y del proyecto. Si el server se cae, no pasa nada: CHAIN sigue sola, guarda lo que tenga que mandarle y
  se lo manda cuando vuelve; mientras, el panel lo dice en gris («Sin server desde las 12:10, trabajando sola»).
  Si el server no es el de siempre, CHAIN no se conecta y lo dice. **«Desconectar»** lo quita; sin server, CHAIN
  funciona como siempre. Los mensajes del equipo siguen llegando por donde llegaban.
- **Carril B:** sí o no. Es un segundo carril que prepara datos y pruebas mientras el principal construye.
- **Abrir su panel** y **Quitar** (lo quita de la lista; sus archivos siguen).

**Este PC:**
- **Principal o PC extra**, **Nombre de este PC** y **PC principal en la red** (solo si es un PC extra).
- **Claude Code:** dónde está. CHAIN lo busca solo; si no lo encuentra, **«Buscar»** o **«Elegir…»**.

**Tu ficha:** **Tu nombre**, **Firma de tu Claude** y **Mis pasos empiezan en**.

**Tu IA:** Claude, Gemini u otra. Con Gemini u otra, CHAIN no te pide Claude Code, sus textos dicen el nombre de tu IA y «Preparar para Gemini» deja las reglas de CHAIN también en el `GEMINI.md` del proyecto.

**Menú Ajustes → Mi ficha** (lo mismo que la ficha «Primera vez»; en un PC sin ficha no sale):
- **Tu área:** programación, interfaz o arte.
- **DSH:** no (recomendado si no tienes cuenta de DeepSeek) o sí (DSH sube los pasos y los documenta).
- **Dos PCs:** no, solo este PC (recomendado) o sí (la cadena se reparte entre dos PCs).
- **Cuándo se suben los pasos:** «Cuando yo los apruebe» (recomendado) o «Solos», cuando el revisor dice que se
  puede entregar.

**Cómo trabajas:** lo que tu Claude tiene que saber de ti en cada proyecto (se apunta una vez, en el panel).

**Novedades → Buscar actualizaciones:** sí o no (ver abajo).

**Informes → Enviar informes de uso y fallos:** sí o no (por defecto, no; ver «Informes de uso y fallos»).

## Cómo se actualiza

CHAIN mira sola si hay una versión nueva al abrirse y una vez al día. Si la hay, te enseña **«Hay una versión nueva ·
Actualizar»** con lo que trae (qué hay nuevo y qué se ha arreglado), antes de que pulses nada. En el panel sale un
botón dorado «⬆ CHAIN x.y.z» que lleva ahí.

![El aviso de versión nueva, con sus novedades](img/aviso-version.png)

Al pulsar **«Actualizar»**, CHAIN descarga la versión nueva, comprueba que ha llegado entera (tamaño y huella),
se cierra un momento, se instala encima y se vuelve a abrir. **Tus proyectos, la cola, tu ficha y tus ajustes se
quedan como estaban**, y si la cadena estaba haciendo un paso, no se corta: se reinicia cuando acaba.

La primera vez que abres CHAIN después de actualizar sale **«Qué ha cambiado»**, con las novedades desde la versión que
tenías (si te has saltado varias, todas juntas). Siempre puedes volver a verlas en **Novedades**.

![Novedades y el ajuste «Buscar actualizaciones»](img/novedades.png)

Sin internet no pasa nada: CHAIN no avisa y sigue como siempre. Si no quieres que busque, desmarca **«Buscar
actualizaciones»** en Novedades.

## Informes de uso y fallos

La primera vez que abres CHAIN te pregunta **«¿Enviar informes de uso y fallos para mejorar CHAIN?»**, con tres
botones: **«Sí»**, **«No»** y **«Ver qué se envía»** (el texto exacto que saldría en ese momento). Por defecto no se
envía nada: sin un «Sí», nada sale de tu PC. Se cambia cuando quieras en la pestaña **Informes**.

Con «Sí», CHAIN prepara como mucho un informe al día y lo guarda primero en tu PC. La primera semana (o siempre, si
marcas **«Enseñarme cada informe antes de enviarlo»**) te lo enseña antes, con **«Enviar»** y **«No enviar»**. En
Informes ves los que faltan por enviar y los enviados, tal cual salieron. Llegan como incidencias de este repositorio
con la etiqueta `informe` (los repetidos se suman a la que ya existe), y si el buzón no responde puedes mandarlo tú
con **«Enviar por GitHub»** (abre la incidencia ya escrita; hace falta una cuenta de GitHub).

![Informes: el permiso, lo que se envía y lo enviado](img/informes.png)

### Qué datos se envían

- la versión de CHAIN, de Windows y de Python;
- un número al azar de tu instalación (no del PC), para contar instalaciones sin saber de quién son; en público
  solo sale su huella;
- si el PC es el principal o uno extra;
- los ajustes que usas: pasos a la vez (el que has puesto, el que recomienda CHAIN y si usaste «Usar lo
  recomendado»), si sincroniza con Perforce antes de cada paso y si usas el carril B (sí o no; sin rutas);
- cuántos proyectos tienes con y sin Unreal y con y sin Perforce (solo números) y cuántas instalaciones viejas de la
  cadena se encontraron;
- cuántos pasos hay hechos, bloqueados, en curso, listos y en espera, y cuánto duraron los de los últimos 7 días; cuántas veces CHAIN
  desbloqueó un paso sola, por motivo (solo números);
- los atascos que detectó el vigilante y si se recuperó solo;
- si «Actualizar la cadena» de un proyecto acabó bien, las veces que CHAIN iba a abrir una página que no existe y,
  en un PC extra, las veces que estuvo libre con pasos en «listo» sin cogerlos;
- cómo llega el % de la semana de Claude: si la línea de estado de Claude Code está puesta y funciona, cuántas horas
  hace del último dato y si tu cuenta no lo da (sí o no; sin rutas);
- los fallos de CHAIN, con su traza **limpia**: solo el archivo de CHAIN, la línea, la función y el tipo de fallo.

**Nunca se envían:** rutas de carpetas, nombres de usuario, de PC, de proyecto, de personas ni de archivos; textos de
encargos, de la cola ni de los mensajes del equipo; claves, contraseñas, correos ni workspaces de Perforce. Antes de
guardar un informe, CHAIN lo pasa por el mismo limpiador que revisa cada versión antes de publicarla: si algo
siguiera pareciendo personal, no lo guarda.

## Si algo falla

- **CHAIN no abre:** vuelve a pasar «Instalar CHAIN» desde el zip. Si sigue, sale un mensaje con la ruta de un archivo
  de registro: pásaselo a quien te dio CHAIN.
- **«Falta Python, que es lo que mueve el panel»:** pulsa «Instalar Python»; se instala solo para ti, sin ventanas, y el panel arranca solo.
- **«No encuentro Claude Code»:** instálalo, entra una vez con tu cuenta y pulsa «Buscar» en el aviso; o «Elegir…» y
  señala `claude.exe`.
- **Perforce no conecta:** en Proyectos, revisa servidor, usuario y workspace y pulsa «Probar». Si no usas Perforce,
  marca «este proyecto va sin Perforce».
- **El panel dice que no se pone al día:** pulsa el botón ↻ del panel.
- **Un paso se queda parado:** en el panel sale en rojo con el motivo. Clic derecho en el paso → «Reanudar» cuando lo
  hayas resuelto.
- **La actualización dice que la descarga no coincide:** no se ha instalado nada y CHAIN sigue como estaba. Vuelve a
  probar más tarde; si se repite, descarga el zip a mano desde Releases.
- **«Es una copia de desarrollo»:** esa CHAIN se actualiza con git, no con el botón.
