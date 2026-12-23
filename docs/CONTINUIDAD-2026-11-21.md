# Continuidad — 21/11/2026

Nota para retomar el **22/11/2026**. El proyecto está en `E:\DeepSeekH\Inmigrantes App\ruta-legal`.

## Estado

- App estática vanilla JS, sin backend, con `localStorage`.
- Build actual: `dist/ruta-legal.html` (~709 KB).
- **227 pruebas pasando**.
- **0 enlaces mal** en la última auditoría; 2 bloqueados por el organismo (403) y 4 no verificables por TLS/timeout.
- Contenido: **35 preguntas**, **32 trámites**, **28 ayudas**, **19 portales online**, **20 formularios/tasas**.

## Lo último que se tocó

1. **Página independiente de Formularios** (`view-formularios`, nav «Formularios»).
   - Buscador por código y filtros.
   - Añadidos **EX-17** (TIE) y **790-012** (tasa TIE).
   - Los modelos EX enlazan a la página oficial de modelos; la 790-012 va a la sede de Policía.
   - Hoja de datos con situación de pareja e hijos.
2. **Cuestionario familiar corregido**:
   - Situación real: soltero, casado (+ tipo de matrimonio), pareja registrada, pareja estable/concubinato, separado/divorciado, viudo, no lo sé.
   - Hijos separados en **comunes**, **solo del solicitante** y **solo de la pareja**.
   - `spanishChildType` distingue hijo común/propio/de la pareja.
   - Un hijo español solo de la pareja **no** abre la vía de progenitor.
   - El PDF y la hoja de datos muestran el desglose.
3. **Enlaces**:
   - ICPP corregido a `https://icp.administracionelectronica.gob.es/icpplus`.
   - Corregidos MITES/ITSS, Cervantes CCSE/DELE, homologación, Registro Civil, justicia gratuita, modelos EX, UGE, Xunta, RAIS/Madrina, sedes autonómicas.
   - Auditor: `python tests/check_links.py --all`.
4. **Renovación TIE (corrección importante)**:
   - Renovación administrativa por Mercurio/sede: hasta **2 meses antes** del vencimiento.
   - TIE física y huellas: **solo desde el día del vencimiento**, nunca antes.
   - Si la policía cita antes, no puede tomar huellas ni renovar la tarjeta.
   - Cambiados `engine.js` (ventanas/avisos), `procedures.js`, `faq.js` y `forms.js`.
5. **Contenido**: nacionalidad (CCSE/DELE, plazos por país), renta, servicios sociales, ONG, ayudas, discapacidad/dependencia/incapacidad, transporte, fraude laboral.
6. **Vivienda**: pregunta si alquila piso, habitación, vive con familiar/amigo sin pagar, es propietario con/sin hipoteca u otra situación, y qué prueba de domicilio tiene. Se muestra en plan, PDF y hoja de datos.
7. **Documentos**: `docsTramites` (terminados) y `docsEnCurso` (en curso/pendientes) están separados. El plan y el PDF no mezclan un certificado emitido con un trámite pendiente.
8. **Familia y convivencia**: pareja, hijos y otras personas que conviven se cargan en el paso 1; la discapacidad/dependencia del titular se pregunta aparte y no se confunde con la de pareja o hijos.
9. **Asilo**: añadida la opción «Renuncié a la protección internacional» y campos separados día/mes/año (`asylumRenouncedDay`, `asylumRenouncedMonth`, `asylumRenouncedYear`), todos opcionales. No se trata como asilo en trámite; el arraigo se referencia desde la renuncia cuando hay mes/año.
10. **Formación**: añadido Bachillerato al nivel de estudios y campos de cursos SEPE terminados/en curso, con especialidad y duración.
11. **Ficha familiar**: nuevo paso «Tu pareja y tus hijos» con ficha de pareja y una ficha por cada hijo (nombre, edad, nacionalidad, vínculo, discapacidad, convivencia y estudios: ESO, Bachillerato, FP Básica/Medio/Superior, Universidad).
12. **Persistencia**: el perfil se guarda automáticamente en el navegador; se guarda el paso actual y se puede descargar/importar una copia JSON. Cambiar un dato no borra el resto.
13. **Navegación**: botón Atrás probado de paso 3 a 2 y a 1; el paso actual se conserva y se puede reanudar.
14. **TIE**: corregida la ficha. La foto (32 × 26 mm, fondo blanco) la lleva el solicitante; en comisaría solo se toman huellas. La TIE se recoge con una segunda cita, normalmente 30-45 días después, en la misma comisaría.
15. **Reagrupación**: se avisa en ficha, vía y FAQ de que solo vale si el familiar está fuera de España; si ya está aquí (turista, irregular o indocumentado), no se reagrupa.
16. **Latinoamericanos**: FAQ con vías de estudio, trabajo y ambas; trabajo 30 h en estudios; no hay visado para buscar trabajo; nacionalidad a 2 años no es visado de entrada.
17. **Residencia y discapacidad**: la situación distingue residencia temporal y larga duración. Si hay discapacidad, se pregunta reconocimiento, grado y vencimiento para el titular, la pareja, los hijos y cada ficha familiar.
18. **Historial de asilo**: se pregunta si el asilo se pidió antes de los 90 días, si se desistió/archivó, y qué pasó después (arraigo por formación, cuenta ajena, residencia aprobada). Si hay residencia posterior, no se muestra sobreestancia ni se trata el asilo como pendiente.
19. **Nacionalidad**: el plazo de 2 años se calcula desde la residencia legal, no desde turismo ni asilo solicitado; CCSE obligatorio y DELE solo para no hispanohablantes.
20. **Asilo histórico**: una hoja blanca o tarjeta roja en «terminados» no mantiene la vía de seguimiento activa; solo cuentan los documentos en curso o un `asylumStage` activo.
21. **Familia individual**: cada miembro tiene situación legal, tiempo en España y necesidad; el plan muestra opciones separadas para pareja, cada hijo y otras personas.
22. **DGT**: fichas de canje de permiso extranjero, permiso B, moto A1/A2/A y profesional C/D con CAP; aviso de que el marco es estatal y cambian Jefatura, centros y autorizaciones locales.
23. **Asilo en una página**: todas las preguntas de asilo se agrupan en un paso propio después de «situación». Si renunciaste/desististe no se pregunta fecha de denegación ni recurso; el tiempo en España se pregunta una sola vez.
24. **Discapacidad de hijos**: grado, vencimiento y reconocimiento solo aparecen en la ficha del hijo cuando se marca que tiene discapacidad o está en trámite; al cambiar a “No”, se ocultan.
25. **Orden del formulario**: titular → datos generales de familia → pareja/hijos → objetivo → resto. El informe final incluye a todos y, si un hijo tiene discapacidad, añade una segunda opción a valorar.
26. **Renovación dinámica**: residencia → años/vencimiento → Mercurio → aprobación → huellas → retirada TIE, con avisos solo en el paso que corresponde.
27. **Alertas históricas**: si hay residencia, TIE o autorización posterior, no se muestran la visa de turista vieja ni los 90 días; solo los plazos actuales.
28. **Nacionalidad calculada**: si faltan meses, el paso 1 dice cuántos y la fecha en que cumple; si ya cumple, lo dice. También se refleja en el PDF.
29. **Acciones condicionadas**: con TIE no se pide padrón histórico; antecedentes solo si hay trámite; huellas solo después del vencimiento; argentinos/peruanos solo CCSE; hijos con ESO en España no necesitan CCSE ni DELE.
30. **Antecedentes por cita**: se pregunta si hay cita y la fecha; si falta más de 3 meses, la app dice esperar; si está cerca, pide el certificado; sin cita, no lo pide.
31. **Padrón por cita**: mismo criterio; con TIE no se pide certificado histórico, y sin cita o con cita a más de 3 meses no se pide el certificado actual.
32. **Gasto documental**: aviso de no pagar sin trámite, autoridad, requisito, vigencia y fecha; homologación y seguro solo con trámite concreto. Protocolo en `docs/GASTOS.md`.
33. **Informe para abogado**: el plan ya no emite vías recomendadas; genera hechos, familia, documentos, fechas y dudas, en pantalla y PDF. Los catálogos y guías quedan como información general.
34. **Razones humanitarias**: añadida vía propia (art. 128 RD 1155/2024), pregunta de supuesto concreto y ficha de trámite; no se concede por pobreza ni es automática.
35. **Empadronamiento**: ficha visible aunque no haya provincia; aviso destacado, requisitos para compartir vivienda, certificado histórico y qué hacer si lo deniegan.
36. **Renovación del padrón**: aviso de renovación cada 2 años para extranjeros no comunitarios sin residencia permanente; UE/EEE y permanentes no obligados. FAQ y ficha actualizadas.
37. **Online**: fichas de Mercurio, Registro Civil, universidades/homologación y enlace directo; se distingue qué es total, parcial o solo cita.
38. **Después de la nacionalidad**: guía ordenada (jura/promesa 180 días, Registro Civil, DNI/pasaporte, padrón, Seguridad Social, sanidad, Hacienda, banco, DGT) y FAQ con distinción entre obligatorio y recomendable.
39. **Modelos EX**: ficha Online con los códigos principales, para qué sirve cada uno y enlace al catálogo oficial de descarga.
40. **Discapacidad y dependencia**: preguntas ordenadas por categoría alfabética; nuevos casos de titular irregular, hijo menor, hijo adulto, dependencia y padres dependientes.
41. **Educación**: fichas de escolarización, libros/material/cheques, comedor/becas y becas generales; FAQ con plazos, documentos y diferencias por comunidad.
42. **Entidades locales**: Diversidades Acolle (Vigo/Pontevedra) en directorio y bloque «Entidades de apoyo en tu zona»; FAQ de asociaciones por provincia.
43. **Asilo 2026**: FAQ con quién puede solicitarlo, qué gana/pierde, por qué no hay probabilidad individual fiable y por qué no es una vía de regularización.
44. **Turista que quiere quedarse**: FAQ con documentos posibles (NIE, padrón, Cl@ve), límites (trabajo/estudios/arraigo) y vías excepcionales desde España.
45. **Primer día en España**: FAQ con orden de prioridades (seguridad/salud, vía legal, padrón, sanidad, menores, entidades, abogado).
46. **Negativa de servicios sociales**: FAQ ampliada con modelo de escrito, registro municipal/autonómico/estatal, Galicia (Xunta/Vigo), resguardo y reclamaciones.
47. **Trabajo sin papeles**: FAQ corregida; denunciar no da residencia automática. Se explican pruebas, arraigo, art. 129 RD 1155/2024 y riesgos de expulsión.
48. **No lucrativa y pensionistas**: fichas de residencia no lucrativa y emprendedor; FAQ con umbral 2026 (2.400 € + 600 €/familiar), pensión de 1.400 €, pareja que trabaja y alternativas.
49. **Entidades de Vigo/Galicia**: COGAMI, Cáritas Tui-Vigo, APAMP, FEGAMP; filtro por provincia y municipio; bloque fijo «Entidades de tu zona» en el directorio para que no lo oculte el filtro de categoría.
50. **Cobertura nacional**: bloque «Redes con sede local o provincial» (Cruz Roja, Cáritas, CEAR, ACCEM, Red Acoge, Cepaim, Médicos del Mundo, Movimiento por la Paz) para cualquier municipio; no se inventan sedes locales.
51. **Auditoría de enlaces**: 187 URLs estáticas y 130 resueltas por provincia/municipio; 0 errores 404. Diversidades pasa a HTTP (su web no tiene HTTPS), se corrigen Concello/Servicios Sociales de Vigo y se retira Movimiento por la Paz (530).
52. **León y Cádiz**: Cáritas León, Diaconía León, Cáritas Cádiz y Fundación Márgenes y Vínculos; se muestran en cualquier municipio de su provincia.
53. **Canales de YouTube**: Expediente Extranjero y Prixline en Ayuda, con aviso de que son canales independientes y no asesoramiento oficial.
54. **Idiomas (fase 1)**: selector en cabecera para español, árabe RTL, francés, inglés y rumano; navegación, portada y avisos traducidos. El contenido legal detallado sigue en español y se avisa en la propia interfaz.
55. **Política de traducción**: no se traduce la prosa larga que el navegador puede traducir; se priorizan navegación, formularios, botones, errores, avisos y RTL. Añadida guía de traducción del navegador con aviso de privacidad.
56. **Mi experiencia**: nueva sección en el menú con testimonio corregido, agrupado por trabajo, vivienda, transporte, burocracia, educación, sociedad y emprendimiento; incluye aviso de opinión personal y corrige la afirmación sobre el paro.
57. **Registros online**: Online nombra la sede autonómica real (Xunta, Junta, Generalitat…), añade registro electrónico autonómico y Registro General del Estado; distingue registro civil, autonómico y estatal.
58. **SEO**: metadatos por sección (título, descripción, keywords, canonical, Open Graph/Twitter), JSON-LD WebSite/WebPage, `robots.txt`, `sitemap.xml`, imagen social e idiomas `?lang=`/hreflang. Limitación: las secciones con hash no se indexan como URLs independientes.
59. **Hijos de la pareja**: botón explícito «Añadir hijo/a de mi pareja» dentro de la ficha de pareja; crea la ficha como «Hijo solo de tu pareja» y conserva el campo general.
60. **Scroll del asistente**: al pasar de paso se descuenta la altura de la cabecera fija y se espera al siguiente frame para que el inicio del formulario quede visible.
61. **Formulario 0-11**: nuevo flujo para individuo o familia con datos personales, documentos, asilo, vivienda e hipoteca, pareja, hijos, discapacidad, ayudas, objetivos, resumen económico y PDF imprimible. Se guarda en `profile.formulario`.
62. **Composición familiar**: el grupo familiar indica cuántas personas son y añade filas con nombre, edad y vínculo (pareja, esposa/esposo, hijo/hija, padres de él/ella, hermanos, abuelos u otros); las fichas de otros integrantes recogen datos, documentos, asilo y vivienda.
63. **Discapacidad sin caducidad**: el certificado del hijo/a permite «No caduca / sin vencimiento»; en ese caso no se pide fecha ni se inventa una caducidad en el informe.
64. **Caché y entrada**: la portada abre el formulario nuevo; assets versionados a `20261122c` para evitar que el navegador cargue un `app.js` antiguo.
65. **Discapacidad sin duplicar**: datos generales deja solo sí/no de discapacidad y dependencia; grado, reconocimiento y vencimiento se piden en la ficha individual del hijo. El botón para quitar hijos de pareja también aparece en el paso general.
66. **Paso 0 del formulario**: «Sobre ti y tu familia» con datos básicos, consulta individuo/grupo, cantidad de integrantes y filas automáticas de relación/edad (pareja, esposa, pareja de hecho, hijo común, hijo de ella/él, padres de él/ella, etc.).
67. **Vínculos de hijos**: etiquetas explícitas «Hijo o hija de ambos», «Hijo o hija de él» y «Hijo o hija de ella» en el formulario nuevo y en el diagnóstico antiguo.
68. **Un solo gasto de vivienda**: si hay hipoteca se pide solo la cuota; si no, solo alquiler/coste. El resumen usa un único importe para evitar duplicarlo.
69. **Composición como fuente única**: nombre y edad de pareja, hijos y otros integrantes se cargan desde el paso 0; en los pasos 5 y 6 se muestran como resumen y no se vuelven a pedir.
70. **Objetivos filtrados**: no se ofrece NIE, TIE o residencia a quien ya los tiene marcados en documentos/residencia; se conservan objetivos distintos como nacionalidad, arraigo o reagrupación.
71. **Resumen de hijos**: cada hijo muestra vínculo, edad, residencia, documentos, estudios, discapacidad/grado/vencimiento, dependencia, ayudas y objetivos; no solo nombre y edad.
72. **Hijos sin gastos**: la vivienda y los suministros no se piden en la ficha de los hijos; se cargan una sola vez en el titular.
73. **Importes vacíos = 0 €**: los campos numéricos en blanco no obligan a escribir cero; el resumen los computa como 0. Pareja/hijos solo muestran gastos si marcan que pagan vivienda o suministros.
74. **Objetivos comunes**: si se marca «Objetivos comunes para todo el grupo familiar», se eligen una vez y se aplican a todos; al desmarcar vuelven los objetivos individuales.
75. **Tipo de contrato**: se distingue indefinido, temporal, fijo-discontinuo, autónomo, sin contrato u otro; si es temporal se pide fecha de vencimiento y se muestra en el resumen.
76. **Titular y asilo**: el paso 1 se llama «Datos personales del titular o jefe de familia» y pregunta si solicitó asilo; el paso 3 solo amplía los detalles si la respuesta es sí.
77. **Discapacidad identificada**: cada bloque del paso 7 muestra el nombre y el rol (titular, pareja, hijo/a u otro) de la persona cuyos datos se están cargando.
78. **Gasto único de vivienda**: hipoteca/alquiler, suministros, comida y suscripciones se cargan solo en el titular y se suman una sola vez; los ingresos sí suman titular y pareja.
79. **Asilo del titular**: si responde que sí en datos personales, el paso 3 muestra año, estado y fecha de la solicitud, igual que la ficha de la pareja.
80. **Permiso de conducir**: se pregunta si lo tiene y de qué país; se añade a documentos y a objetivos como «Obtener o canjear el permiso de conducir».
81. **Permiso individual**: no se aplica como objetivo común; cada adulto sin permiso decide si quiere obtenerlo/canjearlo, y los menores no lo ven.
82. **Ubicación**: «Sobre ti» pregunta dónde está ahora (España, Portugal, UE, Argentina, Latinoamérica, otro); el grupo familiar pregunta dónde está el resto de la familia.
83. **Primera residencia**: cada integrante con residencia legal indica solo mes/año de la primera resolución que le reconoció como residente (temporal, estudios, cuenta ajena o propia); el texto explica que sirve para calcular 2, 5 o 10 años y que no es la fecha del TIE.
84. **Desglose de vivienda**: el resumen separa hipoteca/alquiler total y suministros, y muestra el desglose por integrante; ya no usa solo la cuota del titular.
85. **Informe profesional**: paso 11 con portada, puntos clave, discapacidad reconocida, objetivos y secciones; CSS A4 para imprimir/guardar como PDF, respetando las secciones marcadas en el paso 10.
86. **Informe paginado**: portada con datos generales, una página por integrante y cierre económico; cada página lleva “Página X de Y” y salto de página al imprimir.
87. **Saltos por integrante**: CSS `break-before: page` antes de cada hoja; titular, pareja, hijos y otros integrantes no comparten página.
88. **Comida y suscripciones**: el titular carga comida semanal (×4,33 a mes) y Netflix/Amazon/Disney; se suman al gasto del hogar y se muestran desglosados en el resumen.
89. **Un solo origen de egresos**: pareja, hijos y otros integrantes ya no muestran campos de vivienda/gastos; el resumen usa exclusivamente los importes del titular.
90. **Transporte, varios y créditos**: el titular carga transporte, gastos varios (ropa, extras, salidas) y el total mensual de créditos/compras a plazos; se suman al gasto del hogar y aparecen en el informe.
91. **Hipoteca o alquiler**: el resumen y las páginas del informe muestran “Hipoteca” o “Alquiler” según el tipo de vivienda declarado, no una etiqueta genérica.
92. **Mi plan desde el formulario**: si hay datos en `formulario`, “Mi plan” muestra el informe generado con ellos (paginado, con discapacidad y objetivos) en vez del perfil antiguo del diagnóstico.
93. **Documentos claros**: el paso 2 explica que no se suben archivos ni se consulta la Administración; solo se marca lo que ya se tiene para preparar el informe y la revisión del abogado.
94. **Vista Documentos sin duplicar**: si hay formulario, la vista del menú muestra los documentos ya marcados por integrante y no vuelve a pedir checkboxes.
95. **Matriz familiar de documentos**: tabla con una columna por integrante y una fila por documento, con ✓/— y lista de documentos sin marcar por nadie; imprime en A4.
96. **Menú Descargas**: el menú «Formularios» pasa a llamarse «Descargas» para no confundirlo con el Formulario; la navegación envuelve en varias filas sin desbordar en pantallas estrechas.
97. **Hojas de datos autocompletadas**: al preparar una hoja de Descargas se elige el integrante y se cargan nombre, apellidos, nacionalidad, teléfono, email, entrada, estudios y documentos marcados; se avisa de revisar fechas/números antes de generar.
98. **Formulario completado**: se guarda `completed` al llegar al paso 11; al pulsar de nuevo «Formulario» se abre directamente el Documento final, salvo que se haya reiniciado.
99. **Menú en una fila**: etiquetas compactas (Experiencia, Plan, FAQ, IA, Docs) y espaciado reducido; las 14 opciones caben en una sola fila en escritorio y solo envuelven en móvil.
100. **Auditoría de vías (22/11/2026)**: cada ficha muestra una «Fuente oficial principal»; se corrigieron arraigo social (medios + informe), regularización 2026 (5 meses antes de solicitar), nómada digital (no es la única vía), umbral PAC y se retiró una afirmación no verificada sobre el voto CERA. Se contrastaron BOE, Ministerios de Inclusión, Justicia, Interior y Exteriores.
101. **Formulario multilingüe**: etiquetas y opciones del formulario traducidas a francés, inglés, árabe y rumano; el informe/PDF sigue siempre en español. Ayuda con instrucciones de traducción del navegador en cinco idiomas y aviso de no traducir el PDF.
102. **Tooltips**: archivo aparte `assets/js/data/tooltips.js` con textos en es/fr/en/ar/ro; iconos junto a los campos y casilla «Ayudas» arriba para activar/desactivar. No salen en el PDF.
103. **Teléfonos de urgencia**: 112 primero (universal), 061 sanitario, 062 Guardia Civil, 091 Policía Nacional, 080/085 bomberos, 016, 024 y trata; enlaces `tel:` y aviso de que el 112 puede conectar con intérprete.
104. **Aviso legal y privacidad**: nueva vista `#/legal` enlazada desde el pie y Ayuda; cubre responsable, datos, bases jurídicas, datos sensibles, conservación, GitHub Pages, cookies/localStorage, derechos, AEPD, menores, propiedad intelectual y limitación de responsabilidad. Pendiente completar identidad/NIF/domicilio/email del responsable y revisión jurídica profesional.
105. **Donar**: nueva vista `#/donar` y enlace en menú/pie; explica que la web es gratuita, el tiempo de mantenimiento, invita a un café y enlaza PayPal `hosted_button_id=YPZZZU5ZD4G9Y`; aclara que no es ONG, no da asesoramiento ni desgrava. Los avisos de transparencia y “no dones si…” tienen separación visual.
106. **Abogados**: nueva vista `#/abogados` y menú; aviso destacado de que no se verifica identidad, colegiación, matrícula, honorarios ni resultados; directorio vacío hasta recibir solicitudes; campos de contacto, CTA por GitHub y guía para comprobar colegiación.
107. **Alta de abogados**: vista `#/abogados-alta`; opción gratuita si atienden con aportación voluntaria y 20 €/mes (240 €/año por adelantado) si cobran; formulario con nombre, estudio, matrícula, colegio, contacto, web, citas, domicilio y horario; envío por FormSubmit con correo ofuscado en el código, consentimiento y privacidad actualizada. La opción de pago incluye aceptación expresa del importe anual de 240 €.
108. **Base JSON de abogados**: `assets/js/data/lawyers.json` contiene los registros; `lawyers.js` los carga con fetch y `build.py` inyecta una copia en `dist` para uso sin servidor. 10 registros ficticios marcados DEMO, filtros por localidad, búsqueda por estudio/abogado y orden A-Z/Z-A.
109. **Enlace de alta**: los botones «Quiero aparecer» usan `data-nav="abogados-alta"` además del hash, para que abran la página aunque el navegador mantenga una caché antigua.
110. **Confirmación de alta**: el botón de envío se separa del consentimiento; si FormSubmit responde correctamente, redirige a `#/abogados-gracias` con un mensaje formal de solicitud recibida, aviso de que no se ha pagado y enlaces de vuelta.
111. **Borrador de alta de abogados**: los campos se guardan automáticamente en `localStorage` (`ruta-legal.lawyer-draft`) al escribir; al volver se recuperan con aviso, el consentimiento no se recupera y hay botón para borrar el borrador. Si el envío falla, no se pierde nada.
112. **Ficha pública alineada con el alta**: el JSON usa los mismos campos que el formulario (nombre, estudio, matrícula, colegio, contacto, web, citas, domicilio, localidad, provincia, horario, especialidad, idiomas, mensaje); la matrícula/colegio se muestran y el enlace de citas aparece siempre como botón «Pedir cita».
113. **Pago Voluntario**: etiqueta verde en negrita junto al nombre del despacho/abogado cuando `pagoVoluntario: true`; cuatro registros DEMO simulan despachos sociales/ONG con pago voluntario.
114. **Compromiso de actualización**: aviso antes del formulario y en la declaración: datos actualizados, una actualización gratuita al año, 10 € por solicitud adicional; varios campos en la misma solicitud cuentan como una (email+teléfono el mismo día = 10 €; enero+junio = 20 €).
115. **Portada honesta**: el inicio ya no promete diagnóstico ni “vías que encajan”; explica que el formulario genera un informe descargable y que no evaluamos el caso ni elegimos una vía. CTA «Crear mi informe», cómo funciona y bloque PDF reescritos; i18n y SEO actualizados.
116. **Informe de ejemplo**: el botón «Ver un informe de ejemplo» carga un perfil ficticio en el formulario nuevo (`demoForm`), llega al paso 11 y renderiza el informe real sin errores; probado para que no aparezcan `undefined` ni objetos.
117. **Feedback con gracias**: botón en Ayuda abre una ventana con destinatario, asunto y contenido; solo para errores del sitio, no consultas legales. Al abrir el correo redirige a `#/feedback-gracias` con aviso de enviar el mensaje, email alternativo y enlaces de vuelta.
118. **Prompt IA desde el formulario**: la consulta ya no usa el diagnóstico antiguo ni emite recomendaciones. Genera un prompt con los datos del formulario; por defecto excluye nombre, contacto, salud, discapacidad y asilo, y solo los incluye si se marca la casilla de datos sensibles. Explica qué se puede y no se puede incluir.
119. **Documentos por integrante**: cada hijo y cada integrante adicional tiene su propio bloque de documentos; Docs muestra sus marcas en la matriz familiar, no solo las del titular y la pareja.
120. **Nacimiento y pasaporte**: fecha de nacimiento y número de pasaporte de origen en la ficha del titular, pareja, hijos y otros integrantes; se muestran en el informe y el prompt de IA los excluye por privacidad.
121. **Email de feedback oculto**: la ventana y la página de gracias ya no muestran la dirección; el destinatario se construye con base64 en el código y el correo se abre en la aplicación del usuario. No hay enlace `mailto` visible con la dirección.
122. **Confianza en la portada**: el bloque PDF explica que completar el formulario alimenta Docs, el resumen y el informe; aclara que los datos se guardan en el almacenamiento local, no se envían a ningún servidor de Ruta Legal y solo salen si el usuario descarga el PDF/JSON o pega el prompt en una IA externa.
123. **Elección de PDF**: antes de imprimir se elige PDF básico (recomendado, sin nombre/contacto/pasaporte/fecha exacta/salud/discapacidad/asilo) o completo (aviso de datos sensibles). El informe básico usa roles y oculta esos datos; el completo los incluye.
124. **SEO técnico**: navegación convertida a enlaces rastreables con `?view=`, canonical/OG sin hash, `WebApplication` + `Organization` JSON-LD, `noscript` con contenido y enlaces, sitemap con secciones y `lastmod`, hreflang dinámico y robots con sitemap. Limitación: el contenido profundo sigue renderizándose con JS.
125. **Reserva de admisión**: la página «Quiero aparecer» avisa de que Ruta Legal puede colocar un aviso en el sitio si considera que la solicitud o la información no cumple los estándares, sin dar explicación del caso.
126. **Feedback con FormSubmit**: el aviso de Ayuda envía asunto, contenido y página mediante el mismo sistema que el alta de abogados; no abre el gestor de correo ni muestra la dirección. Si el envío se confirma, redirige a `#/feedback-gracias`; si falla, mantiene el mensaje y muestra error. Privacidad actualizada.
127. **Adaptación móvil/tablet**: viewport correcto, formularios a una columna en móvil, menú desplazable en una fila, informe y filas de datos que se apilan, tablas con scroll, modales y rejillas de precios/donaciones adaptadas.
128. **Capa responsive global**: imágenes/SVG limitados al 100 %, rejillas de catálogo y ayuda con `minmax(min(100%,...))`, compromisos/precios/formularios a una columna en tablet/móvil, botones a ancho completo y modales/informe ajustados a 520 px.
129. **Menú hamburguesa**: en móvil/tablet (≤980 px) el menú se oculta y se abre con un botón accesible `#navToggle`; panel vertical, cierre al elegir sección, clic fuera o Escape; escritorio mantiene la fila completa.
130. **Docs en móvil**: la matriz de documentos se oculta a ≤700 px y se sustituye por tarjetas por documento con cada integrante y su ✓/—, sin scroll horizontal ni columnas cortadas.
131. **GoatCounter**: script de `https://rutalegal.goatcounter.com/count` en `index.html` y `dist`; seguimiento de cambios de vista SPA con `goatcounter.count({path})`; privacidad actualizada (analítica agregada sin cookies, no recibe formularios). Requiere verificar el correo de la cuenta y desplegar.

## Comandos

```bat
cd E:\DeepSeekH\Inmigrantes App\ruta-legal
python tests/check_html.py
node tests/engine.test.js
node tests/familia.test.js
node tests/pdf.test.js
node tests/ui.smoke.js
python build.py
python tests/check_dist.py
python tests/check_links.py --all
```

Abrir: `dist\ruta-legal.html` o `start.bat`.

## Pendiente / siguiente

- Revisar los 4 enlaces no verificables desde este entorno:
  - `https://www.educastur.es/`
  - `https://www.juntadeandalucia.es/`
  - `https://www.juntadeandalucia.es/educacion/`
  - `https://www.sspa.juntadeandalucia.es/`
- Validar el nuevo cuestionario familiar con un caso real de 3 hijos (1 común + 2 de la pareja).
- Revisar el PDF familiar con un abogado y ajustar redacción si hace falta.
- No hay PWA, service worker, despliegue ni backend; se decidió no añadirlos por ahora.
- La fecha de contenido es **20/11/2026**; revisar `docs/FUENTES.md` antes de publicar.

## Archivos clave

- `assets/js/data/questions.js` — cuestionario.
- `assets/js/engine.js` — cálculo familiar y `RL.family`.
- `assets/js/forms.js` — catálogo de formularios.
- `assets/js/app.js` — vistas, formularios y hoja de datos.
- `assets/js/pdf.js` — PDF del plan y desglose familiar.
- `assets/js/data/online.js` — portales y sedes.
- `tests/check_links.py` — auditor de enlaces.
- `docs/FUENTES.md` — base legal.
- `docs/MANTENIMIENTO.md` — mantenimiento.

## Git

Repositorio inicializado en `E:\DeepSeekH\Inmigrantes App\ruta-legal` en este cierre. El commit incluye app, datos, pruebas, documentación y build.

132. **Blindaje de vistas**: formularios antiguos se normalizan al cargar; si una vista falla, muestra un aviso con recarga en vez de quedar en blanco. Añadida prueba de ficha incompleta en Docs y Plan.

133. **Alta de abogados gratuita**: eliminadas tarifas, modalidad de pago, «Pago Voluntario», campos y textos de cobro (€20/mes, €240/año, €10/solicitud). Nuevo documento `#/abogados-consentimiento` con consentimiento RGPD, retirada/supresión en 30 días, declaraciones y firma imprimible; la política de privacidad y el agradecimiento se actualizaron.

134. **Online corregido**: los títulos `Sede electrónica` y `Registro electrónico` se definían como función para usar la comunidad, pero se imprimían como texto. Ahora se resuelven con el contexto regional en la tarjeta y en el buscador.
