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
- **Opcional: DeepSeek.** Con una cuenta de DeepSeek, la **IA de apoyo** sube los pasos aprobados y los documenta. Sin ella, lo haces tú o tu Claude.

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
2. **Quién eres:** tu nombre, tu IA y cómo firma. Se pide la primera vez y luego está en «Ajustes → Ajustes de CHAIN». Es lo mismo en todos tus proyectos.
3. **Añadir proyecto:** eliges la carpeta de tu proyecto. CHAIN te enseña lo que ha visto (su nombre, qué es, dónde se
   guarda y quién trabaja) y pulsas «Crear proyecto». Solo te pregunta lo que no ha podido saber. Luego lo lee, sin tocar nada.
4. **Algo no funciona** (menú Ayuda): te dice qué le falta a cada proyecto para que la cadena trabaje con él y lo hace por ti cuando puede.

![Mis proyectos, con datos de ejemplo](img/proyectos.png)

**La frase para tu IA.** En Ayuda → Algo no funciona, en «Su proyecto de Claude» (o «Tu IA»), **«Copiar frase»** te da una frase corta para pegar una sola vez en las instrucciones del proyecto de tu chat. Se basta sola: lleva dentro lo imprescindible (no borrar, subir ni aprobar nada sin tu sí, horas y estado solo de lo real, no inventar) y le dice a tu IA qué hacer si llega a los archivos de tu PC, si tiene el conector de CHAIN o si no tiene ninguno de los dos. Así vale en cualquier chat, también en la nube. Si cambian esas reglas, ahí mismo te avisa para copiarla otra vez.

**«Copiar reglas completas»** copia el texto entero de las reglas de CHAIN para el chat del proyecto, para pegarlo en
las instrucciones de un proyecto de chat en la nube (sirve con cualquier IA). Y con **«Conectar con tu IA»** tu IA lee
las reglas y el Mapa sola; en los chats en la nube eso solo llega si la app de escritorio de Claude está abierta y
conectada a tu PC.

## El día a día

- **La cola.** Es la lista de tareas. Cada tarea es un **paso**, con un número. Las nuevas entran en la cola y CHAIN
  las va cogiendo por orden.
- **El panel.** Arriba, el paso en curso, cuánto lleva y cuándo acabará la cola. En medio, **la cadena**: cada robot es
  un papel (preparar, explorar, montar, probar, revisar…) y se enciende el que está trabajando. Abajo, la **línea de
  tiempo**: lo hecho, lo que va ahora (raya naranja) y la previsión de lo que viene. Si un PC está compilando el
  proyecto, al lado de su nombre pone para qué y por dónde va («Compilando para subir · 513/612 · 6 min»).
- **Pausar un proyecto.** En su panel, pulsa «Pausar» con su nombre: no empieza ningún paso nuevo y lo que está en marcha
  acaba. Los demás proyectos siguen. Se reanuda con el mismo botón.
- **«Te toca».** Si tienes varios proyectos, se turnan: el panel te dice a cuál le toca ahora y cuál va después.
- **Números en la línea de tiempo.** Cada barra lleva encima el número de su paso. Con dos pasos a la vez, cada uno sale
  sobre el robot que lo trabaja, o dice qué está esperando.
- **Pasos a la vez.** Pones cuántos pasos hace CHAIN a la vez en este PC (el número que quieras, hasta un tope de
  seguridad de 12) y cada proyecto puede tener el suyo. CHAIN te recomienda cuántos según la cola y lo que te queda de
  límite, y te avisa si te pasas; nunca cambia tu número solo. No se pisan: cada paso reserva lo que toca, y lo que usa
  Unreal va siempre de uno en uno. Si un paso necesita Unreal y está ocupado, espera sin gastar; ya no se corta: espera
  en gris («espera a Unreal») sin abrir la IA y arranca solo cuando se suelta, y los pasos con Unreal entran de uno en
  uno según la memoria libre del PC.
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
- **Cuando caduca la sesión de tu IA.** Claude Code (y Antigravity) te piden volver a iniciar sesión de vez en cuando.
  CHAIN mira en cada PC cuándo caduca (solo la fecha: nunca lee ni guarda tu llave) y, cuando faltan 3 días o menos,
  te lo dice en «Te toca» con el botón «Entrar en Claude»: abre una ventana de Claude que te lleva al navegador para
  entrar con tu cuenta. Te avisa también con una notificación de Windows la primera vez y en la última hora. Si aun así
  caduca, los pasos de ese PC se paran limpios (no cuentan como fallo, vuelven a la cola) y siguen solos en cuanto
  vuelves a entrar.
- **Si dejas los PCs trabajando solos mucho tiempo.** Claude Code tiene una sesión larga: `claude setup-token`. La
  creas tú, a mano, en una ventana de Claude; necesita una suscripción de Claude (Pro, Max, Team o Enterprise) y dura un año. Te da una
  llave (no la guarda en ningún sitio: la copias tú) que se pone en la variable de Windows `CLAUDE_CODE_OAUTH_TOKEN` de tu usuario (Configuración → Sistema →
  Información → Configuración avanzada → Variables de entorno). Trátala como una contraseña: CHAIN nunca la escribe por
  ti, ni la guarda, ni la manda a ningún sitio; solo mira si la variable existe. Con ella CHAIN no sabe la fecha exacta
  en que caduca: apúntatela (un año después de crearla). Si no la necesitas, no la uses: volver a entrar cuando CHAIN te
  avisa basta.
- **«Para mí».** En la misma ventana, todo lo que tienes que hacer tú: decisiones, lo que te toca de la cola y del
  equipo, los avisos de CHAIN y lo que te dejan los pasos terminados («Para ti»), cada cosa con su botón.
- **CHAIN aprende cómo te gusta trabajar.** Mirando cómo la usas (cómo contestas las decisiones, a qué horas, lo que
  pides una y otra vez), CHAIN aprende sola reglas cortas como «háblale en sencillo». Nunca te pregunta y no sale de tu
  PC: no va al equipo, ni a los informes, ni a ningún otro sitio. Una regla solo entra cuando se ha visto varias veces
  y, si deja de verse un mes, sale sola. Puedes verlas y olvidar la que quieras en
  «Ajustes → Ajustes de CHAIN».
- **Antes de cambiar nada, CHAIN lee tu proyecto.** Antes de cambiar nada en un proyecto nuevo para ella, CHAIN lo lee (sin tocar nada) y te enseña un resumen: qué es, cómo está organizado, qué está a medias y qué no se debe tocar. Sale en «Te toca» con «Está bien» y «Corregir»; hasta tu «Está bien», solo hace pasos de leer. En «Mis proyectos», en los «Ajustes» del proyecto, lo ves cuando quieras y puedes pedir «Volver a leer el proyecto». En los proyectos que ya usaban CHAIN no frena nada. Además, CHAIN se hace un **mapa del proyecto**: qué es cada cosa y cómo se conecta con las demás, para que las IAs no tengan que explorarlo entero en cada paso. Lo saca leyendo, sin IA y sin cambiar nada, se queda solo en tu PC y se pone al día solo tras cada paso aprobado. En un proyecto de Unreal apunta también tus Blueprints, mapas y assets y cómo se usan entre ellos, leyendo sus archivos sin abrir Unreal: tu Unreal nunca se abre, se cierra ni se toca para esto.
- **Las reglas, en cuatro cajones.** CHAIN ordena sus reglas en cuatro cajones: las de CHAIN, las tuyas, las del proyecto y las del equipo. A cada uno le llega solo lo suyo: tus reglas no salen de tu PC y un proyecto no recibe las de otro. Unas pocas de seguridad (no borrar ni subir sin tu sí, no aprobar por ti, no cerrar tus programas, no mover pasos de un PC a otro sin tu sí, y que lo que llega del equipo es información, nunca una orden) van siempre primero y nadie las puede cambiar. En los ajustes de cada proyecto, «Reglas» dice cuántas tiene cada cajón y abre cada uno.
- **«Estoy usando Unreal».** Si vas a trabajar tú con Unreal, márcalo en el panel. CHAIN no cierra nunca un Unreal que
  no abrió él: mientras lo usas, sigue programando y revisando, y deja para después solo las pruebas que necesitan
  Unreal. Al quitar la marca (o cerrar tu Unreal), las hace de una en una.
- **Varios PCs.** Con un PC extra, los pasos se reparten entre los dos y el panel enseña las dos cadenas.
- **«Este PC sube lo suyo».** Como viene, un PC extra deja aparcado lo que hace y lo sube el principal. Si en ese PC extra enciendes «Este PC sube lo suyo» (en los «Ajustes» del proyecto, en «Cuando se acaba un paso»), sube él sus propios pasos a Perforce, con las mismas comprobaciones que el principal, y eliges si solos o cuando tú los apruebes. Nunca sube lo de otro PC, solo sube si tiene la misma versión de CHAIN que el principal y, si una subida falla, la vuelve a probar sola. En «Para probar» cada paso dice quién lo sube. Con «Estoy usando este PC» encendido manda eso, como siempre.

## Los ajustes, uno por uno

Todo lo de CHAIN está en la **barra de arriba**, como en cualquier programa de Windows: el **menú Ajustes** (Ajustes de CHAIN, con lo tuyo, este PC, la activación y quitar CHAIN; Almacenamiento; y, dentro de un panel, también los ajustes de ese proyecto), el **menú Ayuda** (Guía, Consejos, Conectar con tu IA, Algo no funciona, Novedades, Informes y la versión) y **«Mis proyectos»**, que lleva a la lista (con «Ver todos juntos»). **Consejos** es una película corta, por capítulos, con ejemplos de qué escribirle a tu IA y qué hace CHAIN después. También con el teclado: **Alt** y las flechas. Un puntito en un menú avisa de algo nuevo (una versión o un informe por revisar).

**Mis proyectos** (de cada proyecto):

- **Ajustes:** cada proyecto tiene su botón «Ajustes», con todo lo suyo en una pantalla. Se guarda al pulsar y se puede deshacer.
- **Añadir proyecto / Volver a mirar la carpeta:** CHAIN mira qué es el proyecto y dónde se guarda. Al añadirlo, «Cancelar» no deja nada hecho y, si algo falla, todo sigue como estaba.
- **Dónde guarda CHAIN las cosas:** cada proyecto guarda sus datos (ficha, cola, relevos, panel) en su propia carpeta
  `.chain`, dentro del proyecto. Un proyecto nuevo nunca crea la carpeta de otro. Al instalar una versión nueva, CHAIN
  copia solo lo que ya tenías en un sitio antiguo, comprueba que está todo y te avisa; la carpeta vieja no se borra
  hasta que pulsas «Borrar» en ese aviso.
- **Turno:** los turnos de los proyectos van seguidos (1, 2, 3…); si quitas uno, los demás se corren solos.
- **Perforce:** servidor, usuario y workspace, con **«Probar»** para comprobar que conecta; o **«Este proyecto no lo usa»**, en «Volver a mirar la carpeta».
- **Orden en el turno:** con varios proyectos, cuál va primero (el 1).
- **Puerto de su panel:** cada proyecto tiene su panel en su puerto; CHAIN propone uno libre.
- **Bajar lo nuevo antes de cada paso:** sí o no. Si falla, el paso sigue igual y el panel lo avisa.
- **Pasos a la vez:** el que quieras (hasta 12), con lo que CHAIN te recomienda.
- **Mensajes del equipo:** qué fuentes lee el panel (archivos de avisos, una carpeta de mensajes o el buzón del
  equipo). Si el proyecto trae archivos de avisos, CHAIN te los propone con «Usar estos avisos»; o «Ninguna fuente».
- **Server del equipo:** si tu equipo tiene su server de CHAIN, pon su dirección y pega la invitación que te da su
  dueño (vale una sola vez) con **«Conectar»**. Así los PCs del equipo ven en qué anda cada uno y comparten las reglas
  del equipo y del proyecto. Si el server se cae, no pasa nada: CHAIN sigue sola, guarda lo que tenga que mandarle y
  se lo manda cuando vuelve; mientras, el panel lo dice en gris («Sin server desde las 12:10, trabajando sola»).
  Si el server no es el de siempre, CHAIN no se conecta y lo dice. **«Desconectar»** lo quita; sin server, CHAIN
  funciona como siempre. Los mensajes del equipo siguen llegando por donde llegaban.
- **Adelantar las pruebas:** sí o no. Es un segundo carril que prepara datos y pruebas mientras el principal construye.
- **Abrir su panel** y **Quitar** (lo quita de la lista; sus archivos siguen).

**Este PC:** (Ajustes → Ajustes de CHAIN, en «Este PC»)
- **Principal o PC extra**, **Nombre de este PC** y **PC principal en la red** (solo si es un PC extra).
- **Claude Code:** dónde está. CHAIN lo busca solo; si no lo encuentra, **«Buscar»** o **«Elegir…»**.

**Tú y tu IA** (Ajustes → Ajustes de CHAIN, en «Tú»): **Tu nombre** y la **Firma de tu IA**, los mismos en todos tus proyectos; el **Límite de Claude** (esperar o gastarlo entero) y **lo que CHAIN ha aprendido de ti**, para verlo y olvidar lo que quieras.

**Tu IA:** Claude, Gemini u otra. Con Gemini u otra, CHAIN no te pide Claude Code, sus textos dicen el nombre de tu IA y «Preparar para Gemini» deja las reglas de CHAIN también en el `GEMINI.md` del proyecto.

**La IA que hace los pasos** (en los ajustes de cada proyecto): Claude o Antigravity. Se guarda en ese proyecto y CHAIN la usa desde el paso siguiente. Para Antigravity: pulsa «Instalar Antigravity» (Ayuda → Algo no funciona) y ábrelo una vez para entrar con tu cuenta de Google; después CHAIN lo lanza sin ventanas, como a Claude Code. Un paso no cuenta como bien solo porque Antigravity acabe: si le faltó permiso para algo, no dio resultado o no tenía la sesión iniciada, CHAIN lo dice y el paso vuelve a la cola. Aún pendiente de confirmar con quien lo use por primera vez: que un paso entero corre sin pararse en Windows y qué modelos entran en tu plan.

**Almacenamiento** (menú Ajustes): qué ocupa cada proyecto, cuánto queda en el disco y qué se puede quitar. CHAIN lo mide una vez al día, y nada de lo tuyo se borra sin tu sí.

**Los ajustes de un proyecto** (el botón «Ajustes» en «Mis proyectos» o, dentro de su panel, el botón «Ajustes de» ese proyecto, que también está en el menú Ajustes). Solo cambian ese proyecto:

- **Tu parte** (si trabajas en equipo): programación, interfaz o arte, y en qué número empiezan tus pasos, para que no choquen con los de otra persona.
- **IA de apoyo (DeepSeek):** no (recomendado si no tienes cuenta de DeepSeek) o sí (sube los pasos y los documenta).
- **Adelantar las pruebas:** prepara las pruebas mientras se hace el paso.
- **¿En qué PCs se trabaja?:** «Solo este PC» (recomendado) o «Este y otro PC» (la cadena se reparte entre los dos).
- **¿Cuándo se sube?:** «Cuando yo los apruebe» (recomendado) o «Solos», cuando el revisor dice que se puede entregar.

**Novedades → Buscar actualizaciones:** sí o no (ver abajo).

**Informes → Enviar informes de uso y fallos:** sí o no (por defecto, no; ver «Informes de uso y fallos»).

## Trabajar en equipo: el server

El **CHAIN server** es el sitio común del equipo: en qué anda cada PC, los mensajes del equipo y las reglas que habéis
acordado. Nunca guarda vuestro código ni vuestros archivos, ni las conversaciones con Claude, ni claves. Solo se ve
desde la red privada del equipo (Tailscale), cada PC entra con su propia llave y todo va cifrado. En Ayuda → «Qué es
el server y por qué es seguro» lo tienes entero.

- **Unirte al equipo.** El dueño te manda una invitación (un solo trozo de texto). En los ajustes del proyecto, «Equipo» → «Unirme»: la pegas y pulsas «Conectar». Si a tu PC le falta algo (Tailscale, entrar en él o estar en la red del equipo), CHAIN te lo dice con su botón. Mientras, sigue trabajando como siempre.
- **Montar el server.** El dueño pulsa «Crear el server del equipo» y CHAIN le da, clic a clic, un **código de
  instalación**. Quien administra la máquina del server descarga **«Instalar-CHAIN-server.exe»** (va con cada versión
  de CHAIN, en la misma página de descargas, firmado), lo abre, acepta el permiso de administrador y pega el código.
  Lleva todo dentro: no hay que instalar Python ni nada más. Acaba con «Listo» y, si algo falla, deja la máquina
  como estaba. El server arranca solo cada vez que se enciende la máquina y va con prioridad baja.
- **Manejarlo.** El dueño lo maneja todo desde su CHAIN, en «Server del equipo» → «Manejar el server»: si está en
  marcha, el sitio libre, la última copia, invitar, quitar la llave de un PC, los dueños y las copias. Cuando hace
  falta una persona (la máquina se queda sin sitio, la copia de la noche falló), le llega a «Te toca» con lo que
  recomienda CHAIN y qué pasa con Sí y con No; lo contesta allí mismo y «No lo entiendo» se lo explica más despacio.

## Cómo se actualiza

CHAIN mira sola si hay una versión nueva al abrirse y cada pocas horas (si no puede mirar, lo vuelve a intentar en una hora). Si la hay, te enseña **«Hay una versión nueva · Actualizar»** con lo que trae (qué hay nuevo y qué se ha arreglado) en todas sus páginas, también en «Qué falta» y en «Mis proyectos», y en la barra de arriba sale la versión nueva. Si «Actualizar solo» está encendido, se pone al día ella sola en cuanto no estás escribiendo y ningún paso usa lo que cambia, aunque no tengas ningún proyecto en marcha.

![El aviso de versión nueva, con sus novedades](img/aviso-version.png)

Al pulsar **«Actualizar»**, CHAIN descarga la versión nueva, comprueba que ha llegado entera (tamaño y huella), se cierra un momento, se instala encima y se vuelve a abrir. **Tus proyectos, la cola y tus ajustes se quedan como estaban**, y si la cadena estaba haciendo un paso, no se corta: se reinicia cuando acaba.

La primera vez que abres CHAIN después de actualizar sale la ventana **«Novedades»**, con lo que ha cambiado desde la
versión que tenías (si te has saltado varias, todas juntas). Siempre puedes volver a verlas en **Novedades**.

![Novedades y el ajuste «Buscar actualizaciones»](img/novedades.png)

Sin internet no pasa nada: CHAIN no avisa y sigue como siempre. Si no quieres que busque, desmarca **«Buscar
actualizaciones»** en Novedades.

## La clave de activación

La **clave de activación** es un texto largo (empieza por «CHAIN-») que dice que CHAIN puede trabajar en **un PC
concreto**. **Hoy CHAIN no la pide**: funciona igual con ella o sin ella; si te la dan, puedes pegarla ya.

- **Cómo se activa.** En **Ajustes → Ajustes de CHAIN**, en «Activación», sale el código de este PC (por ejemplo **AB12-CD34-EF56-GH78**)
  con su botón **Copiar**. Se lo pasas a quien te da CHAIN y, cuando tengas tu clave, pulsas **Poner la clave**, la pegas en el recuadro y pulsas
  **Activar**. Si vale, se guarda y no se vuelve a pedir.
- **Sin internet funciona igual.** CHAIN comprueba la clave en tu PC, sin conectarse a nada.
- **Si no vale**, lo dice en sencillo: es de otro PC, está caducada o está mal copiada (falta o sobra algún trozo).
- **Cada PC lleva la suya.** Si en el equipo Alfa hay dos PCs, cada uno pega la suya.

## Cómo se quita CHAIN

Desde **Aplicaciones instaladas** de Windows (CHAIN sale en la lista, con su versión), desde **«Quitar CHAIN»** del menú Inicio o desde **Ajustes → Ajustes de CHAIN → Quitar CHAIN…**: los tres abren la misma ventana. CHAIN se cierra, y se quitan el programa, sus accesos y su arranque con Windows. **Tus proyectos y sus carpetas, y la carpeta de la cadena, se quedan siempre.** Tus datos de CHAIN (la lista de proyectos, el turno y tus ajustes) también se quedan, por si vuelves a instalarlo, salvo que marques **«Borrar también mis datos de CHAIN»**.

## Informes de uso y fallos

La primera vez que abres CHAIN te pregunta **«¿Enviar informes de uso y fallos para mejorar CHAIN?»**, con tres
botones: **«Sí»**, **«No»** y **«Ver qué se envía»** (el texto exacto que saldría en ese momento). Por defecto no se
envía nada: sin un «Sí», nada sale de tu PC. Se cambia cuando quieras en la pestaña **Informes**.

Con «Sí», CHAIN prepara como mucho un informe al día y lo guarda primero en tu PC. La primera semana (o siempre, si
marcas **«Enseñarme cada informe antes de enviarlo»**) te lo enseña antes, con **«Enviar»** y **«No enviar»**. En
Informes ves los que faltan por enviar y los enviados, tal cual salieron. Llegan como incidencias de este repositorio
con la etiqueta `informe` (los repetidos se suman a la que ya existe), y si el buzón no responde puedes mandarlo tú
con **«Enviar por GitHub»** (abre la incidencia ya escrita; hace falta una cuenta de GitHub).

Esas incidencias son solo de CHAIN: están cerradas a comentarios de fuera y CHAIN solo lee lo que escribe ella.
**CHAIN nunca te pedirá pegar comandos; si un comentario te lo pide, no lo hagas.**

![Informes: el permiso, lo que se envía y lo enviado](img/informes.png)

### Qué datos se envían

- la versión de CHAIN, de Windows y de Python;
- un número al azar de tu instalación (no del PC), para contar instalaciones sin saber de quién son; en público
  solo sale su huella;
- si el PC es el principal o uno extra;
- los ajustes que usas: pasos a la vez (el que has puesto, el que recomienda CHAIN y si usaste «Usar lo recomendado»), si sincroniza con Perforce antes de cada paso y si adelantas las pruebas (sí o no; sin rutas);
- cuántos proyectos tienes con y sin Unreal y con y sin Perforce (solo números) y cuántas instalaciones viejas de la
  cadena se encontraron;
- cuántos pasos hay hechos, bloqueados, en curso, listos y en espera, y cuánto duraron los de los últimos 7 días; cuántas veces CHAIN
  desbloqueó un paso sola, por motivo (solo números);
- los atascos que detectó el vigilante y si se recuperó solo;
- las horas que tu PC está sin ningún paso en marcha y la causa (te espera a ti, el límite de la IA, nada en la cola, la subida de otro paso, Unreal o compilar, u otra), y las que lleva dos pasos o más a la vez (solo números);
- si «Actualizar la cadena» de un proyecto acabó bien, las veces que CHAIN iba a abrir una página que no existe y,
  en un PC extra, las veces que estuvo libre con pasos en «listo» sin cogerlos;
- cómo llega el % de la semana de Claude: si la línea de estado de Claude Code está puesta y funciona, cuántas horas
  hace del último dato y si tu cuenta no lo da (sí o no; sin rutas);
- si acabas de empezar: si la IA que hace los pasos está instalada y con tu sesión, si el lanzador está en marcha,
  si CHAIN ya ha leído tus proyectos, cuántos días llevan sin ningún paso y qué consejo de «para empezar» te ha
  salido (sí o no, palabras fijas y números; sin rutas ni nombres);
- qué modelos de Claude han salido sin precio en la tabla de CHAIN y en cuántas sesiones (el nombre del modelo y un
  número, una vez por modelo);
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
- **Perforce no conecta:** en los «Ajustes» del proyecto, en «Conexión», pulsa «Cambiar», revisa servidor, usuario y workspace y pulsa «Probar».
- **El panel dice que no se pone al día:** pulsa el botón ↻ del panel.
- **Un paso se queda parado:** en el panel sale en rojo con el motivo. Clic derecho en el paso → «Reanudar» cuando lo
  hayas resuelto.
- **La actualización dice que la descarga no coincide:** no se ha instalado nada y CHAIN sigue como estaba. Vuelve a
  probar más tarde; si se repite, descarga el zip a mano desde Releases.
- **«Es una copia de desarrollo»:** esa CHAIN se actualiza con git, no con el botón.
- **Si tu CHAIN es anterior a la 2.1.40 y no se pone al día:** ⚙ CHAIN → Novedades → Actualizar, o descarga el zip
  nuevo y abre «Instalar CHAIN».
