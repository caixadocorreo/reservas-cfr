# Sistema de reserva de espazos · CFR de Vigo — Guía de uso

*Última actualización: 14/12/2026 (nova identidade visual segundo a Xunta de Galicia; calefacción automática no Google Calendar; axuda da app ampliada)*

Aplicación web para que o persoal asesor solicite reservas de aulas e recursos do centro, con calendario de ocupación en tempo real, exportación para a cartelería TV e descarga en PDF. Publicada en GitHub Pages e conectada a un Google Sheet como base de datos.

URL en produción: `https://caixadocorreo.github.io/reservas-cfr/`

---

## 1. Acceso

A aplicación está protexida por PIN. Na pantalla de inicio:

- **Código PIN**: o PIN do centro (cámbiase no código, ver sección 8)
- **Iniciais**: as 3 letras que identifican á persoa asesora (primeira letra do nome + primeira letra de cada apelido, en maiúsculas). Exemplo: Ana Martínez García → `AMG`

A relación de iniciais e nomes reais está na folla `Asesoras` do Google Sheet, só accesible internamente.

### Validación das iniciais
A aplicación comproba que as iniciais introducidas correspondan a unha persoa asesora real, contra unha lista de códigos válidos cargada desde `CSV_ASESORAS_URL`.

**Importante — privacidade**: esa URL debe publicar **unicamente a columna de códigos** (columna A da folla `Asesoras`), **nunca** a columna de nomes reais (columna B), xa que calquera CSV publicado en Google Sheets é accesible publicamente por quen teña a ligazón. Se se quere manter a folla `Asesoras` orixinal sen publicar (como ata agora), pódese crear unha folla auxiliar só coa columna de códigos e publicar esa.

Se `CSV_ASESORAS_URL` non está configurada (valor `PENDENTE_URL_ASESORAS`) ou falla a súa carga, a validación **desactívase automaticamente** e só se comproba que se escribiron 3 letras — non se bloquea o acceso a ninguén por un problema de rede ou configuración.

---

## 2. Calendario de ocupación

Vista principal da aplicación. Mostra todas as reservas do sistema con código de cores segundo o estado:

| Cor | Estado |
|---|---|
| 🟠 Laranxa | Pendente de aprobación |
| 🟢 Verde | Aprobada |
| 🔴 Vermello | Rexeitada |

### Vistas dispoñibles
- **Semana** — luns a sábado da semana seleccionada, con navegación anterior/seguinte. Os sábados aparecen en gris claro. Os domingos non se mostran.
- **Mes** — mes completo con navegación anterior/seguinte. Os domingos en gris.
- **Set–Dec** — vista cuadrimestral (setembro a decembro)
- **Xan–Mar** — vista trimestral (xaneiro a marzo)
- **Abr–Xuñ** — vista trimestral (abril a xuño)

### Filtros
Na parte superior do calendario pódese filtrar por **espazo**, por **estado** e, mediante a casa de verificación **"As miñas reservas"**, amosar unicamente as reservas da persoa conectada. Os filtros combínanse entre si.

### Detalle dunha reserva
Premendo en calquera evento do calendario ábrese un panel con todos os datos.

**Cancelar unha reserva propia**: se a reserva é túa (mesmas iniciais que a persoa conectada) e segue **Pendente**, aparece un botón **"Cancelar esta reserva"**. Pide confirmación, márcaa como `Rexeitada` e engade a nota `[Cancelada pola persoa asesora]` en Observacións, para diferenciala dun rexeitamento da persoa responsable. Non é posible cancelar reservas xa `Aprobada` ou `Rexeitada` dende aquí, nin reservas doutra persoa.

### Actualización automática
O calendario recarga os datos do Sheet cada **60 segundos**.

### Exportar a PDF
En todas as vistas aparece o botón **🖨️ Descargar PDF** que abre o diálogo de impresión do navegador en formato A4 apaisado. O PDF inclúe:
- Cabeceira con "Reserva de espazos · CFR de Vigo" e o período
- Eventos con aula, horario, iniciais e código
- Cores por estado conservadas

### Exportar semana para Sesións (cartelería TV)
Na vista **Semana** aparece tamén o botón **📋 Exportar semana para Sesións**, que abre unha xanela cos datos tabulados das reservas Aprobadas (tipo AFI, Formación PFPP ou Cesión de espazo a terceiros) da semana efectivamente seleccionada nesa vista, listos para copiar (botón **Copiar**) e pegar na folla de Sesións da cartelería TV. As reservas en "Espazo externo" nunca se inclúen aquí (aínda que sexan doutro tipo), xa que a TV só reflicte actividade presencial no CFR.

**Importante**: a semana que se exporta é a que marcan as frechas ‹ › **dentro da propia vista Semana**, non a que se estea a ver noutra vista (Mes, Set–Dec, etc.). Se navegaches a outra semana na vista Semana e despois miraches o calendario noutra vista, ao volver a exportar seguirá a usar a última semana navegada na vista Semana. Antes de exportar, comproba que a data que aparece na cabeceira do calendario (ao carón das frechas) coincide coa semana que queres.

---

## 3. Informes de ocupación

Pestana **"📊 Informes"**. Calcúlase enteiramente no navegador a partir das reservas xa cargadas (non fai falta tocar o Sheet nin o Apps Script).

### Período
Despregable con: Este mes, Mes pasado, Este trimestre, Curso actual (setembro–xuño), Ano natural actual, ou **Personalizado** (mostra dous selectores de data). Ao premer **"Xerar informe"** calcúlanse os datos dese rango.

### Contido do informe
O informe conta **só as reservas `Aprobada`**, en todos os modos (as pendentes e rexeitadas xa non se contan nin se desagregan).

- **2 tarxetas de resumo**: reservas Aprobadas e horas reservadas (a suma das horas de cada reserva).
- **Horas de ocupación por espazo**: gráfico de barras coas horas reservadas en cada aula/espazo, de maior a menor. Se unha reserva ocupa varios espazos, as súas horas contan en cada un.
- **Reservas por tipo de actividade**: gráfico de barras (AFI, Formación PFPP, Reunión interna, Videoconferencia, Docencias compartidas).
- **Reservas por persoa asesora**: táboa coas iniciais e o número de reservas de cada unha.

Os gráficos son barras HTML/CSS sinxelas, sen ningunha libraría externa — coherente co resto da aplicación, que é un único ficheiro sen dependencias de rede.

### Descargar en PDF
Botón **"🖨️ Descargar PDF"** (aparece despois de xerar un informe). Reutiliza o mesmo mecanismo de impresión do navegador que xa usa o calendario (A4 apaisado): xera unha cabeceira co período e agocha os controis do formulario, deixando só o resultado.

### Recordatorios de calefacción (.ics)
Na parte inferior da pestana Informes, o cadro **"🔥 Recordatorios de calefacción (.ics)"** xera un ficheiro de calendario para importar en Google Calendar, Outlook, etc. Serve para lembrar que espazos hai que deixar cos acumuladores acesos o día anterior.

**Que inclúe**
- Só reservas en estado `Aprobada`, de todos os tipos.
- Todos os espazos do CFR, **excepto "Espazo externo"**.

**Regras dos recordatorios**

| Actividade | Recordatorio | Hora |
|---|---|---|
| Luns | Domingo anterior | 20:00 |
| Martes, mércores, xoves | Día anterior (luns, martes, mércores) | 20:00 |
| Venres e/ou sábado | Un único recordatorio o **xoves**, cos espazos de cada día desagregados e aviso de **calefacción e alarma** | 10:00 |

- Se non hai actividade venres nin sábado, non se crea recordatorio o xoves.
- **Todos os xoves do período** créase ademais un evento propio, ás 10:00, **"📋 Exportar semana para Sesións"**, que lembra exportar a semana seguinte (luns a sábado). A descrición indica cantas reservas `Aprobada` de formación (AFI, Formación PFPP, Cesión de espazo a terceiros; sen "Espazo externo") hai nesa semana no momento de xerar o ficheiro, ou avisa de que non hai ningunha. Ese número pode cambiar se se aproban máis reservas despois. Leva as mesmas convidadas que o resto de eventos.
- **Formato das liñas:** cada liña da descrición é **unha reserva**: aulas separadas por coma, horario, iniciais da persoa asesora e código da actividade (ou o tipo de actividade se non ten código). Exemplo: `• Aula 1, Aula 2 (16:30–19:30) · AMG · V2601001`. As reservas da mesma persoa, data, horario e actividade agrúpanse; se as aulas teñen horarios distintos, saen liñas separadas. Ordénanse por hora de inicio e despois por aula. As listas de apagar mostran a actividade que usou esa aula ese día. O ANPA só aparece como "ANPA". O título da actividade non se inclúe.
- **Apagar a calefacción**: nos eventos das 20:00 engádese, se procede, a lista de espazos que hai que **apagar ese mesmo día**: os usados ese día que ao día natural seguinte non teñen actividade. A comparación é **por espazo** e usa todas as reservas `Aprobada` (tamén as posteriores ao final do período exportado). Un sábado apágase sempre (o domingo non hai actividade); un venres, o que non se use o sábado; un xoves, o que non se use o venres. Se o mesmo día hai que deixar acesos e apagar, é **un único evento** con dúas listas ("DEIXAR ACESOS para mañá" e "APAGAR hoxe"). Se non hai nada que acender nin apagar ese día, non se crea evento. Os xoves hai así dous eventos: o das 10:00 (venres/sábado, con alarma) e, se hai que apagar, o das 20:00.
- Cada evento dura 30 minutos e ten alerta ao comezo.
- Período por defecto: próximas 2 semanas. Tamén: 4 semanas, este mes, mes seguinte ou datas personalizadas (refírese ás datas das actividades).
- Non se xeran recordatorios cuxa data xa pasou.

**Importante**
- Cada evento ten un identificador estable por data. Se volves exportar e importar, os eventos existentes **actualízanse** en vez de duplicarse (o comportamento exacto depende do cliente de calendario; recoméndase comprobalo cunha primeira proba).
- Se unha reserva se cancela ou se rexeita, o seu evento **non se borra** automaticamente do calendario: hai que eliminalo a man.
- É unha descarga puntual: non se actualiza soa. Convén volver exportar despois de aprobar reservas novas.
- Non require cambios no Apps Script.

**Convidadas por correo (menú ⚙️ Axustes)**
- A pestana **⚙️ Axustes** permite gardar o correo das **persoas convidadas** (varios, separados por coma) e, opcionalmente, o **correo da organizadora** (o da conta do calendario onde se importa).
- Se hai convidadas, cada evento do `.ics` leva `ATTENDEE`; se hai tamén organizadora, o ficheiro vai como `METHOD:REQUEST` (convite) e, se non, como `PUBLISH`.
- **Non está garantido** que Nextcloud ou Google envíen o correo ao importar; depende do cliente. Hai que verificalo cunha proba. Se non chega, unha alternativa é enviar o `.ics` por correo desde o Apps Script.
- Os axustes gárdanse **só no navegador** (`localStorage`): non se comparten entre equipos e perdense se se limpan os datos do navegador.

### Calefacción automática no Google Calendar
Alternativa automática ao `.ics` (que **se conserva**): o Apps Script crea, actualiza e **borra** sozinho os recordatorios nun calendario de Google chamado **"Calefacción CFR"**. Usa a mesma lóxica que o `.ics` (acender, apagar, aviso do xoves con alarma, Sesións, ANPA), cun horizonte de **28 días** por diante.

**Cando se actualiza**
- **Cada noite**, arredor das 22:00.
- **Uns minutos despois de cambiar a folla `Reservas`** (por exemplo, ao poñer unha reserva en `Aprobada`) e despois de substituír unha reserva desde a app. Varios cambios seguidos axúntanse nunha soa actualización. Google non garante a hora exacta dos activadores, así que non é instantáneo.
- Os cambios na folla `ANPA` recóllense na seguinte actualización. Para forzalo, executa `sincronizarCalefaccion` no editor.

**Como se comporta**
- Se unha reserva se cancela, rexeita ou cambia, o evento **bórrase ou actualízase** (co `.ics` había que facelo a man).
- Cada evento leva ao final da descrición unha liña `[ref: …]`: é como o script o recoñece. **Non a borres.** Os eventos sen esa liña (os teus) non se tocan.
- Os eventos que xa comezaron ou pasaron non se tocan. Non edites a man os eventos do script: os cambios sobrescríbense na seguinte actualización.
- Cada evento dura 30 minutos e ten aviso emerxente e por correo á hora do evento (`AVISO_MINUTOS`).
- Se a folla `ANPA` ten un erro, **non se toca o calendario** e o erro queda na folla `Erros`.

**Primeira instalación** (unha soa vez)
1. No Google Sheet: **Extensións → Apps Script**. Substitúe o código polo do ficheiro `AppsScript-reservas-cfr.gs`. Se o `ID_FOLLA` non coincide co teu, déixao co teu valor.
2. En **Configuración do proxecto**, comproba que o fuso horario é **Europe/Madrid** e que o tempo de execución é **V8**.
3. Executa a función `simularCalefaccion`. Google pedirá autorización (se avisa de "aplicación non verificada": **Avanzado → Ir a…**, é o teu propio script). Abre o **Rexistro de execución** e comproba que os recordatorios son os esperados. Esta función **non toca** o calendario.
4. Executa `instalarCalefaccionAutomatica`. Crea o calendario "Calefacción CFR", instala os activadores e fai a primeira sincronización.
5. **Implementar → Xestionar implementacións → (lapis) → Nova versión → Implementar** (o código de `doPost` cambiou).
6. Comproba en Google Calendar o calendario novo. Para evitar avisos duplicados, **deixa de importar o `.ics`** no calendario antigo e borra os eventos de calefacción que xa importaras.

**Axustes** (constantes ao comezo da sección do script)
- `CONVIDADAS_CALEFACCION`: correos que se engaden coma convidadas a cada evento (baleiro = ningunha).
- `ENVIAR_CONVITES`: só ten efecto se hai convidadas; **non comparte o calendario** (para iso, Compartir nos axustes do calendario en Google Calendar). A pestana ⚙️ Axustes da app só afecta ao `.ics`. `false` por defecto. Con `true`, Google envía un correo de convite por evento e convidada ao **crear** o evento. Nas contas persoais Google limita os correos diarios dos scripts (arredor de 100 destinatarios ao día segundo a documentación de Apps Script, que convén revisar), así que a primeira carga pode chegar ao límite. Proba primeiro con poucas convidadas.
- `DIAS_HORIZONTE` (28) e `AVISO_MINUTOS` (0).
- Para parar a automatización: executa `desinstalarCalefaccionAutomatica` (non borra o calendario).

**Cambiar de conta de Google**
1. Coa conta antiga, executa `desinstalarCalefaccionAutomatica` (quita os activadores e non borra o calendario).
2. Se se pasa a propiedade da folla á conta nova, o Apps Script vai con ela (comproba na axuda de Google Drive que a transferencia está permitida entre esas contas). Se se fai unha copia da folla, cambian o `ID_FOLLA`, a URL da implementación web (en `index.html`) e as ligazóns CSV publicadas (seccións 6 e 7).
3. Coa conta nova, repite os pasos 3, 4 e 5 da primeira instalación, coa implementación en «Executar como» a conta nova.
4. O calendario antigo segue na conta antiga. Se o script non pode acceder a el, debería crear un novo na conta nova, pero **non se probou**: comproba que non queden dous calendarios.
5. A conta que instala os activadores e a de «Executar como» da implementación web deben ser a mesma; se non, o script podería crear un segundo calendario baleiro.

**Que non está verificado** (só se probou con simulacións, non en Google real; comproba na primeira semana)
- Que o aviso con 0 minutos de antelación se acepte (se non, o script usa 1 minuto).
- Que `sendInvites` e as convidadas se comporten como se espera.
- Que os activadores de cambio na folla se executen cando se edita a man (non se executan cando é o propio script quen escribe).
- O calendario non se sincroniza só co Nextcloud corporativo: existe en Google Calendar.

### Planning de limpeza (pestana "🧹 Limpeza")
Calcúlase no navegador a partir das reservas `Aprobada`, sen "Espazo externo". Pódese ver **un día** ou **unha semana** (luns a venres), cos botóns Hoxe, Anterior e Seguinte, e imprimir en PDF (A4). Tamén está no modo consulta.

**Horario da persoa de limpeza:** luns a venres, de 08:30 a 15:30. O sábado non vén.

**Regras de cada día**
- **Prioridade 1:** espazos usados na xornada anterior e que se volven usar hoxe. Hai que limpalos antes do primeiro uso. Móstrase o límite ("Antes das HH:MM") e un aviso ⚠ se ese uso empeza antes das 15:30, con só a franxa dispoñible (ou "uso antes de empezar a limpeza").
- **Prioridade 2:** espazos usados na xornada anterior e sen uso hoxe, co seu próximo uso.
- **Xornada anterior:** o día anterior; o **luns**, o venres e o sábado.
- Os espazos ordénanse por andar (planta baixa, 1º, 2º) e dentro de cada andar por nome. Os que non se usaron na xornada anterior non aparecen. O ANPA non entra.

**Venres**
| Actividade | Venres pola mañá | Venres pola tarde |
|---|---|---|
| Só venres | Normal (08:30–15:30) | — |
| Só sábado | Normal, e os espazos do sábado aparecen como "Preparar para o sábado" | — |
| Venres e sábado | Reducida (08:30–12:30) | Mantemento xeral a última hora (baños, papeleiras, o máis groso), cos espazos usados ese venres e os do sábado |

Cando o venres leva mantemento de tarde, os espazos usados ese venres consíderanse limpos o luns, salvo que tamén se usasen o sábado.

**Recadro para anotar a man (só ao imprimir):** cada día leva ao final unha sección **"Aulas con café o día anterior (anotar a man)"** con 3 filas en branco (Aula e Observacións), para apuntar as aulas libres onde se serviu café sen reserva e hai que limpalas. O luns refírese ao venres e ao sábado. Non aparece na pantalla nin os sábados e domingos.

**Límites:** non hai número de asistentes nin estado real de limpeza; o planning supón que cada espazo se limpa cando toca. Cambia se despois se aproban ou cancelan reservas. Non coñece festivos nin días sen persoal.

### Modo consulta (persoal administrativo)
Ligazón directa de só lectura: `https://caixadocorreo.github.io/reservas-cfr/?consulta`

- Abre directamente, **sen PIN nin iniciais**.
- Mostra só as reservas `Aprobada`, con todos os datos da reserva, incluída a persoa responsable (iniciais).
- Vistas: Calendario (semana, mes e demais vistas), Informes (só aprobadas), Limpeza e PDF, e unha Axuda propia.
- **Non** hai Nova reserva, cancelar, "As miñas reservas", filtro de estado, Axustes, exportación para Sesións nin recordatorios de calefacción.
- Refrescase cada 60 segundos; Google pode tardar uns minutos en publicar os cambios do Sheet.
- O rótulo "Modo consulta · só reservas aprobadas" aparece na cabeceira.
- A ligazón normal (sen `?consulta`) segue pedindo PIN e iniciais.

**Aviso de seguridade:** non é un control de acceso real. Quen teña a ligazón pode abrila, e os datos saen dos mesmos CSV publicados do Sheet, accesibles a quen teña a súa ligazón. O modo consulta só evita que o persoal poida reservar ou cancelar por erro.

---

## 4. Nova reserva

### Paso 1 — Tipo de actividade

**Tipos dispoñibles:**
- **AFI** → activa catálogo, campos de código/título e táboa de sesións múltiples
- **Formación PFPP** → activa catálogo, campos de código/título e táboa de sesións múltiples
- **Reunión interna** → sen código nin sesións múltiples
- **Videoconferencia** → sen código nin sesións múltiples
- **Docencia compartida PFPP** → sen código nin sesións múltiples
- **Docencia compartida AFC** → sen código nin sesións múltiples
- **Cesión de espazo a terceiros** → campos de código/título libres (sen catálogo) e táboa de sesións múltiples, coma AFI

Para **AFI** e **Formación PFPP** aparece un despregable de **catálogo** que auto-enche o código e o título. Se a actividade non está no catálogo, escríbese manualmente.

**Cesión de espazo a terceiros**: para cando unha entidade externa ou outro centro da rede de formación solicita usar un espazo do CFR para algo que non depende de nós (presentacións, continuación de actividades centralizadas con profesorado do ámbito do noso centro, etc.). Ao escoller este tipo, aparece un campo obrigatorio **"Quen o solicita (entidade, centro, persoa de contacto…)"**, que se engade automaticamente ás Observacións como `[Solicitado por: <texto>]`. Esta actividade **si** se inclúe na exportación para a cartelería TV (a diferenza de "Espazo externo"), xa que aquí o profesorado está fisicamente no CFR.

### Paso 2 — Data e horario
Só visible para tipos de sesión única (Reunión interna, Videoconferencia, Docencias compartidas).
- Data (mínimo: hoxe), Turno, Hora inicio, Hora fin, Pausa-café

**Horario predefinido**: selector con catro franxas de tarde habituais (16:30–19:30, 16:30–20:30, 17:00–20:00, 17:00–21:00) que preenche automaticamente Hora inicio, Hora fin e pon o Turno en "Tarde". A opción por defecto "Persoalizado" non toca nada, para poder escribir calquera outro horario (incluídas mañás) a man.

### Paso 3 — Espazos
- Indicar se hai persoas con **mobilidade reducida** — se Si, só se mostran espazos de planta baixa
- Engadir espazos un a un co botón "+ Engadir"

**Espazos dispoñibles:**
| Espazo (nome exacto) | Andar | Accesible |
|---|---|---|
| `Aula 0` | Planta baixa | Si |
| `Salón de actos` | Planta baixa | Si |
| `Polo A` | Planta baixa | Si |
| `Polo B` | Planta baixa | Si |
| `Aula 1` | 1º andar | Non |
| `Aula 2` | 1º andar | Non |
| `Aula 3` | 1º andar | Non |
| `Aula 4` | 1º andar | Non |
| `Aula 5` | 1º andar | Non |
| `Aula 6` | 1º andar | Non |
| `Aula 7` | 2º andar | Non |
| `Aula 8` | 2º andar | Non |
| `Espazo externo` | — | Si (sempre visible) |

**Espazo externo**: para actividades que se desenvolven fóra do CFR por necesidade de instalacións (por exemplo, un pavillón cedido por un centro educativo para iniciación a deportes urbanos). Ao seleccionalo, aparece un campo obrigatorio **"Onde se realiza (centro, enderezo…)"**; ese detalle engádese automaticamente ás Observacións como `[Espazo externo: <texto>]`. Pódese combinar cun espazo do CFR na mesma reserva. Non está suxeito ao filtro de mobilidade reducida nin á detección de conflitos de espazo (por ser un cubo xenérico, non un espazo físico único que se poida dobre-reservar dende aquí), pero **si** conta como unha barra propia nos informes de ocupación (§3).

### Paso 4 — Sesións (AFI, Formación PFPP e Cesión de espazo a terceiros)
Táboa onde se engade unha fila por cada día de formación:

| Campo | Contido |
|---|---|
| Data | Data de cada sesión |
| Hora inicio | Hora de comezo |
| Hora fin | Hora de remate |
| Relator/a(s) | Pode variar por sesión. Separar por `;` se hai varias persoas |
| Recursos | Recurso necesario ese día |
| Café | Si ou Non para esa sesión |

Botón **"+ Engadir sesión"** para ir completando. Ao enviar, xérase unha fila no Sheet por cada sesión (mediante unha chamada a un Google Apps Script). O campo Turno de cada sesión non se pide: calcúlase automaticamente a partir da hora de inicio (antes das 14:00 → Mañá; a partir das 14:00 → Tarde).

**Horario predefinido por sesión**: cada fila ten un pequeno selector, enriba do campo Hora inicio, coas mesmas catro franxas de tarde do Paso 2. Ao escoller unha, preenche Hora inicio e Hora fin desa fila; a opción "Persoalizado" (por defecto) deixa escribir calquera outro horario a man.

**Duplicar sesión**: cada fila inclúe un botón **⧉ Duplicar esta sesión**, que engade unha nova fila xusto despois da orixinal copiando todos os seus valores (data, horario, relator/a(s), recursos e café). É útil cando varias sesións comparten o mesmo horario e relator/a e só cambia a data: duplícase a fila e edítase unicamente o que sexa distinto.

**Solapamento entre sesións da mesma reserva**: se dúas ou máis filas da táboa teñen a mesma data cun horario que se solapa entre si (erro típico ao duplicar unha sesión e esquecer cambiar a data), a aplicación **bloquea** a previsualización e o envío ata que se corrixa, indicando cales sesións conflitúan.

**Segundo recurso (caso pouco habitual)**: se unha sesión precisa dous recursos á vez (por exemplo, kit audiovisual de radio e un carro de portátiles), o enlace **"+ outro recurso"** debaixo do selector de Recursos engade un segundo selector. Os dous valores gárdanse xuntos na columna Recursos, separados por `;`.

### Paso 4 — Recursos (só para tipos de sesión única)
Selección de recursos. A lista cárgase desde a folla `Recursos` do Sheet.

**Recursos actuais:**
- Carro 1 (21 portátiles)
- Carro 2 (21 portátiles)
- Carro 3 (30 portátiles)
- Kit audiovisual (Radio)
- Kit audiovisual (Vídeo)

### Paso 5 — Observacións
Campo de texto libre para información adicional.

### Estilo dos textos (título e relatores/as)
Ao previsualizar unha reserva, a aplicación **corrixe automaticamente o formato** e avisa do que cambiou:

- **Título da actividade:** minúscula agás a primeira letra. Exemplo: `Plan De Automatización De Procesos` → `Plan de automatización de procesos`. Conserva as **siglas** (palabras xa en maiúsculas de 2 a 6 letras, como AFI, PFPP, TIC), as palabras con números e os numerais romanos soltos (I, V, X). Se o título está todo en maiúsculas non pode distinguir as siglas e pásao todo a minúscula (agás a primeira letra): revisa o resultado.
- **Títulos do catálogo:** non se tocan (por exemplo, "Plan Anual de Formación").
- **Relatores/as:** cada palabra con maiúscula inicial e o resto en minúscula (`ana MARTÍNEZ garcía` → `Ana Martínez García`). As partículas `de, da, do, dos, das, del, la, las, los, y, e` van en minúscula (`María José López de la Fuente`). Varias persoas, separadas por `;`.
- **Aviso:** se un nome ten menos de tres palabras (sen contar partículas), móstrase un aviso para indicar nome e dous apelidos. **Non bloquea** o envío.
- **Observacións:** non se tocan. **Cesión de espazo a terceiros:** o campo de solicitante e a columna de relator/a non se tocan, porque poden levar entidades.
- A corrección faise sobre os campos do formulario (vese o resultado) e repítese ao enviar. Se algo non está ben, edita o campo e volve previsualizar.
- Só afecta ás reservas **novas**; as que xa están no Sheet non se modifican.
- **Límite:** non distingue nomes propios no título (Galicia, Vigo, Moodle…); quedarían en minúscula. Os nomes compostos con partículas pouco habituais tamén poden precisar revisión manual.

### Previsualización e envío
Antes de enviar móstrase un resumo completo. Ao confirmar, xérase unha fila no Sheet por cada sesión co estado `Pendente`.

**Validacións de horario**: tanto ao previsualizar coma ao confirmar o envío, a aplicación **bloquea** se falta a data ou o horario nalgunha sesión, se non se engadiu ningunha sesión (AFI/PFPP), ou se a hora de fin non é posterior á hora de inicio.

**Detección de conflitos de espazo**: ao previsualizar, a aplicación comproba se algún dos espazos seleccionados xa ten unha reserva `Pendente` ou `Aprobada` na mesma data cun horario que se solapa, e se é así móstrase un aviso laranxa co detalle do conflito (espazo, data, horario, tipo e persoa da reserva existente). É un **aviso, non un bloqueo**: a persoa pode confirmar igualmente a reserva a pesar do aviso, xa que a decisión final correspóndelle á persoa responsable na aprobación. Como o calendario se actualiza cada 60 segundos, en casos moi puntuais (reservas feitas segundos antes) podería non detectarse un conflito real.

O botón **Confirmar e enviar** desactívase automaticamente mentres dura o envío (amosa "Enviando...") para evitar reservas duplicadas por premer varias veces seguidas.

**Se falla o envío**, a aplicación distingue dous casos e retira da lista as sesións xa enviadas correctamente en ambos:
- **Fallo de conexión real** (a petición nunca chegou ao servidor): é seguro premer "Confirmar e enviar" de novo, xa reintentará só o que falta.
- **Resposta non lexible do servidor**: a petición *si* chegou e puido gardarse igualmente, pero o navegador non recibiu unha resposta que puidese interpretar (pode ocorrer por particularidades das Web Apps de Apps Script). Neste caso o aviso indícao explicitamente e recomenda **comprobar a folla `Reservas` antes de reintentar**, para non duplicar datos que xa estean gardados.

**Aviso por peche accidental**: se se toca calquera campo do formulario de Nova reserva e se intenta pechar ou recargar a pestana sen enviar, o navegador mostra un aviso de confirmación para evitar perder o traballo sen querer.

Se o envío falla por un erro do propio sistema (non por un problema de conexión do navegador), queda **rexistrado automaticamente na folla `Erros`** do Sheet, con data, mensaxe de erro e os datos que se intentaron enviar. Os fallos de rede que non cheguen a chegar ao Apps Script (por exemplo, sen conexión) non poden quedar rexistrados aí, xa que o servidor nunca chega a velos.

Cada fila (sesión) envíase de xeito independente ao Sheet:
- Se todo se envía correctamente, móstrase un aviso de éxito e a aplicación volve ao calendario.
- Se falla o envío dalgunha fila (por exemplo, por un problema puntual de conexión), as filas que **si** se enviaron correctamente retíranse automaticamente da táboa de sesións, e queda un aviso visible (non desaparece só) indicando cantas se enviaron e cantas fallaron. O botón "Confirmar e enviar" volve estar dispoñible para reintentar **unicamente** o que falta, sen risco de duplicar o que xa chegou ao Sheet.

Se os fallos de envío se repiten de forma insistente (non puntual), convén revisar os *logs* de execución do Apps Script: **Extensións → Apps Script → Execucións**.

---

## 5. Xestión de reservas (persoa responsable)

A persoa responsable traballa directamente no **Google Sheet**:

1. Abre a folla `Reservas`
2. Na columna **P (Estado)**, cambia o valor mediante o despregable: `Pendente` → `Aprobada` ou `Rexeitada`
3. Pódese modificar calquera campo antes de aprobar (espazo, horario, etc.)
4. O calendario web reflicte o cambio no seguinte ciclo de recarga (máximo 60 segundos)

**Consello**: usa **Datos → Crear un filtro** para ordenar e filtrar por estado, data ou espazo sen alterar a orde real dos datos nin o CSV publicado.

**Consello**: revisa de cando en vez a folla `Erros` (§6) para detectar reservas que fallaron ao intentar gardarse — a persoa que as intentou enviar puido non decatarse se o fallo non foi definitivo á primeira.

---

## 6. Fonte de datos — Google Sheet

### Folla `Reservas`
| Columna | Campo |
|---|---|
| A | Timestamp |
| B | Asesora (iniciais) |
| C | Data (AAAA-MM-DD) |
| D | Turno |
| E | Hora inicio |
| F | Hora fin |
| G | Espazos (separados por `;`) |
| H | Tipo |
| I | Código |
| J | Título |
| K | Relator/a(s) (separados por `;`) |
| L | Recursos |
| M | Pausa-café |
| N | Mobilidade reducida |
| O | Observacións |
| P | **Estado** (`Pendente` / `Aprobada` / `Rexeitada`) |

### Folla `Catalogo`
| Columna | Campo |
|---|---|
| A | Tipo (`AFI` ou `Formación PFPP`) |
| B | Código |
| C | Título |
| D | Activo (`Si` / `Non`) |

### Folla `Recursos`
| Columna | Campo |
|---|---|
| A | Nome do recurso |
| B | Activo (`Si` / `Non`) |

### Folla `Asesoras`
| Columna | Campo |
|---|---|
| A | Código (3 letras) |
| B | Nome completo |

*Nota de privacidade*: esta folla en si non se publica. Para a validación de iniciais (§1), só se publica a columna A (código) — nunha folla auxiliar se non se quere tocar a orixinal. A columna B (nome completo) non debe publicarse nunca en CSV.

### Folla `ANPA`
Serve **só** para os recordatorios de calefacción do `.ics`. O ANPA é un espazo que usa o alumnado do centro de primaria de enfronte e ten acumuladores xestionados polo CFR. Non é un espazo de reservas: non aparece no calendario, nos Informes nin na cartelería TV.

| Columna | Campo |
|---|---|
| A | Desde (AAAA-MM-DD) |
| B | Ata (AAAA-MM-DD) |
| C | Días da semana: `Lun`, `Mar`, `Mér`, `Xov`, `Ven` (separados por coma). O sábado non se admite. |
| D | Excepcións (opcional): datas AAAA-MM-DD que se quitan do intervalo, separadas por coma |

- A primeira fila é a cabeceira. Cada fila seguinte é un intervalo cos días da semana en que se usa.
- Unha data solta é unha fila con `Desde` igual a `Ata`; nese caso a columna `Días` pode quedar baleira.
- Exemplo: `2026-11-02 | 2026-12-18 | Mar, Xov | 2026-12-08`.
- **Recoméndase formatear as columnas A, B e D como texto simple** (Formato → Número → Texto simple) para que Google non cambie o formato das datas. Tamén se aceptan datas DD/MM/AAAA.
- No `.ics`, o ANPA conta coma un espazo máis (sen horario) e aplícanse as mesmas regras de acender o día anterior e apagar se ao día seguinte non hai actividade. Se o venres só ten ANPA (sen actividade do CFR), **non hai aviso conxunto do xoves ás 10:00**: o ANPA acéndese o xoves ás 20:00 e apágase o venres ás 20:00. Se o venres ou o sábado hai actividade do CFR, o ANPA entra na lista do aviso do xoves (con alarma).
- Nas datas, o formato recomendado é AAAA-MM-DD, pero tamén se acepta DD/MM/AAAA (ano de catro díxitos). Varias excepcións na columna D sepáranse con coma, punto e coma ou espazo.
- Ao exportar, a app le a folla nese momento. Se hai erros (data mal escrita, día non válido…), **avisa co número de fila e o texto que non entendeu, e non xera ficheiro**, para non dar un calendario incompleto. Google pode tardar uns minutos en publicar os cambios.

**Como activala**
1. No Google Sheet, crea unha folla chamada `ANPA` coas catro columnas.
2. Arquivo → Compartir → Publicar na web. No diálogo hai dous desplegables:
   - O primeiro: elixe **só a folla `ANPA`** (non "Documento completo").
   - O segundo vén por defecto en "Páxina web": cámbiao a **"Valores separados por comas (.csv)"**. Se se deixa en "Páxina web", a app recibe HTML e dá erro (a mensaxe di que a ligazón devolve unha páxina web).
   - Preme Publicar e copia a ligazón, que debe rematar en `output=csv`. Pode ser un documento propio aparte, con ligazón propia.
3. En `index.html`, substitúe o valor de `CSV_ANPA_URL` (`PENDENTE_URL_ANPA`) pola ligazón e sube o ficheiro a GitHub. A ligazón da folla ANPA xa vén **posta de fábrica** nas versións entregadas desde 26/11/2026; só hai que cambiala se se republica a folla con outra ligazón. Se ao subir un `index.html` o ANPA deixa de aparecer no `.ics` (falta a liña "ANPA: N data(s) lida(s)" debaixo da lista), comproba que `CSV_ANPA_URL` non volveu a `PENDENTE_URL_ANPA`.
4. Mentres a constante siga en `PENDENTE_URL_ANPA`, o `.ics` xérase sen ANPA.

### Folla `Config`
| Columna | Campo |
|---|---|
| A | `PIN` |
| B | Valor do PIN |

### Folla `Erros`
Créase automaticamente pola primeira vez que un envío falla. Non hai que crear nada previamente.

| Columna | Campo |
|---|---|
| A | Timestamp |
| B | Mensaxe de erro |
| C | Datos recibidos (bruto, en formato JSON) |

---

## 7. Constantes CSV no código

| Constante | Folla |
|---|---|
| `CSV_RESERVAS_URL` | Reservas (calendario) |
| `CSV_RECURSOS_URL` | Recursos (formulario) |
| `CSV_CATALOGO_URL` | Catálogo de actividades |
| `CSV_ASESORAS_URL` | Códigos de asesoras (só columna A, para validar o login) |
| `CSV_ANPA_URL` | Datas de uso do ANPA (só para os recordatorios de calefacción do `.ics`) |

---

## 8. Cabeceira

A cabeceira ten fondo azul `#007bc4`, o escudo da Xunta de Galicia á esquerda, o título «Reserva de espazos · CFR de Vigo» en negrita branca e, debaixo, a persoa conectada (ou «Modo consulta · só reservas aprobadas»). O logo Xacobeo 2027 queda á dereita. Escudo e logo están embutidos en base64 (PNG) no código.

### Identidade visual (14/12/2026)

- **Só cambia o aspecto**: cores, tipografía, cabeceira, menús, botóns, táboas e iconas. A lóxica, os datos e as claves de almacenamento non cambiaron.
- **Cores**: azul `#007bc4`, azul escuro `#002b4a`, branco e as tramas `#80bde2`, `#bfdef0` e `#e6f2f9`; texto `#4d4d4d`. Os estados (erro, aviso, éxito) levan sempre icona e texto.
- **Tipografía**: `Xunta Sans`. Non está embutida: cómpre que estea instalada no dispositivo co nome exacto «Xunta Sans»; se non, úsase unha fonte de reserva (Segoe UI/Arial).
- **Escudo**: obtido recortando o ficheiro «marca-negativo.png» (versión negativa). Se se dispón da versión positiva oficial, substitúese o PNG da cabeceira (`.header-escudo`).
- **Tamaños**: variables `--escudo-alto` e `--escudo-marxe` ao comezo do `<style>`.
- **Iconas**: os emojis substituíronse por iconas SVG dunha cor (sprite `#sprite-iconas-xunta`). Os ficheiros `.ics` seguen levando os seus emojis nos textos dos eventos.
- **Teclado**: as pestanas, as seccións da axuda e os eventos do calendario pódense usar con Tab, Enter e Espazo.
- Copia da versión anterior: `index_antes_identidade_xunta.html`.

---

## 9. Cambiar o PIN

1. Descarga o `index.html` de GitHub
2. Busca: `const PIN_CORRECTO = '...'`
3. Substitúe o valor
4. Sube de novo a GitHub

---

## 10. Engadir novos recursos

1. Abre a folla `Recursos` do Sheet
2. Engade fila co nome e `Si` en Activo
3. O formulario actualízase automaticamente

---

## 11. Engadir actividades ao catálogo

1. Abre a folla `Catalogo` do Sheet
2. Engade fila con Tipo, Código, Título e `Si` en Activo
3. O despregable actualízase automaticamente

---

## 12. Engadir novos espazos

1. Descarga o `index.html` de GitHub
2. Busca: `const ESPAZOS_TODOS = [`
3. Engade: `{ nome: 'Nome', andar: 'Planta baixa', accesible: true },`
4. Sube de novo a GitHub

---

## 13. Actualización do sistema

Para cambios no **contido** (recursos, catálogo, estados): editar o Google Sheet.

Para cambios no **código ou deseño** (`index.html`):
1. Editar o ficheiro `index.html`
2. Subir a GitHub en `caixadocorreo/reservas-cfr`
3. GitHub Pages actualízase en poucos minutos

Para cambios no **backend** (Apps Script — o código que recibe as reservas e as escribe no Sheet):
1. No Google Sheet: **Extensións → Apps Script**
2. Editar o código e gardar
3. **Implementar → Xestionar implementacións → (icona lapis) → Nova versión → Implementar**. É imprescindible crear unha nova versión; gardar o código só non abonda para que os cambios cheguen á URL que xa usa a aplicación.
