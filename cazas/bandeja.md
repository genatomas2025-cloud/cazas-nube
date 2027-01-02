# Bandeja — los ganadores del día, en tarjetas

Salida del programa de caza ([[automatizar-la-caza-de-winners]]). **Cada sesión deja acá como máximo
2 tarjetas por día**, una por producto ganador. Diez líneas cada una, nada más. La evidencia
completa (keywords, conteos, descartes) queda en `RAW/cazas-auto/` y **no se le muestra al dueño**
salvo que la pida.

> **Regla:** «pocos infoproductos ganadores por día y por mercado, por qué es ganador, qué se puede hacer
> con él, y el link de su biblioteca de anuncios. Nada de informes largos.» Si un día no sale ninguno que
> cumpla la vara, se escribe **una línea** («XX <fecha>: nada que pase la vara; se barrió X, Y, Z») —
> **nunca se rellena el podio**.

**Vara para tener tarjeta:** pasa el gate (no marca personal + embudo verificado o WhatsApp con la oferta
en el copy) **y** además cohorte de **10 o más** ads con 7+ días activos de un solo page_id. No se suman fanpages hermanas ni se compensa el volumen con la
longevidad de un ad suelto. Lo que pasa el gate pero no llega a la vara va como una línea de *señal*, no
como tarjeta.

**Cómo se revisa:** Claude muestra las tarjetas en el chat y **el dueño decide con palabras** — `Idea`
(se crea la ficha del producto) · `tirar` (a `descartados.md` con su motivo) · `re-cazar <fecha>` ·
`profundizar` (vuelve a [[cola]]). Nadie edita este archivo a mano. Las tarjetas decididas bajan al
histórico.

---

## Pendientes de revisión

<!-- TARJETAS-ES: la sesión ES inserta sus tarjetas del día justo debajo de esta línea -->

ES 2027-01-02: nada que pase la vara; se re-midieron por page_ids las señales pendientes (Templanza, C-Ingeniería, Plantillas Premium, Educa Virtual, Mente estoica, Serie Oficios/Durlock, Tu Solucion Digital, Listo para Usar).

**Señales del día ES (2027-01-02):**
- Templanza (1295901480275112, PE): 18 / 18 con 7+ d (piso, 18 activos; antes 29 / 50): 11 ads «TRAUMA con mapas visuales» de una sola tanda (~11 d, misma fecha de creación) + 7 «Partituras» de ~29 d; solo 2 fechas de creación distintas (<3) y la oferta «6 mayores genios» ya no está activa: no pasa el filtro de zombis por API; re-medir 01-09.
- C-Ingeniería (837918803252851, PE): 0 / 12 con 7+ d; relanzó todo como «Enero 2027» (RNE 66 manuales S/ 49, Ley 32069 + 6 Excel S/ 49, 5 cursos + 3D S/ 100), creado 01-01; la cohorte se reinició; re-medir 01-09.
- Plantillas Premium (1434763969725651): 9 / 30 con 7+ d, corte láser / Neón Flex / Mini Yesitos; mecanismo = archivos para producir objetos; a un ad de la vara, no entra por el mecanismo.
- Educa Virtual (943911375463323): 3 activos («Kit IPI», comisión, 380 páginas a $31), 0 con 7+ d; cayó de 10 a 3.
- Mente estoica (1375445832328328): 0 activos (apagó los 50+ ads de lead magnet del 12-23).
- Serie Oficios (1334674903071850): «Durlock en mapas visuales» bajó de 9 a 3 ads activos (~26 d); 1 ad nuevo («¿Cuántos montantes lleva?», 01-01); la cohorte se apagó.
- Tu Solucion Digital (1095087657010449, ya tarjeta 12-24): 5 / 50 con 7+ d (est. 58); los ~18 ads de la tarjeta rotaron y hay una tanda nueva de ~40 «Tus fotos…» de hace ~5 d y un test «tu pack ideal» de hoy; re-medir 01-09.
- Listo para Usar (1515025068353280, ya tarjeta 12-24): ≥40 / 50 con 7+ d (est. 78; antes 18 / 50); maduró, ads de ~26 d en «Técnicas proyectivas» y «Lacan» y SKUs nuevos del 12-26 (Neurociencias, TCC, Freud-Lacan-Jung-Klein, final de febrero); refuerza la tarjeta del 12-24.


### 🎯 Pack 3x1 «+300 productos de papelería» imprimible (agendas, calendarios y cuadernos con tus fotos) — Tu Solucion Digital · `packs-low-ticket/papeleria-imprimible-tu-solucion` (nodo nuevo, apareció por huella el 2026-12-24) · 2026-12-24 · sesión ES (mañana)
- **Qué es:** pack de papelería imprimible/personalizable («Pack 3x1: +300 productos de papelería»; creativo hermano «Tus fotos en calendarios, agendas y cuadernos»). Precio, entregable y checkout no visibles por API (moneda del ad: USD).
- **Por qué es ganador:** cohorte 7+ **18 / 44 activos** de un solo page_id (los 44 visibles, bajo el tope) · el más viejo creado ~2026-11-28 (≈26 días) y sigue activo · 17 ads de «Pack 3x1» a lo largo de ≥6 fechas distintas + 26 de «Tus fotos…» creados entre 12-16 y 12-24 (operador vivo, ángulo nuevo en rotación) · sin cara en los títulos.
- **Qué hacer:** modelar el pack «3x1» de papelería imprimible con ángulo de personalizar con tus fotos · destino: mercado hispano u otro que elijas al revisar. Verificar en la PC qué entrega, el precio y si el mecanismo es el archivo imprimible (no el objeto físico) antes de decidir.
- **Ads Library:** MX https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1095087657010449&search_type=page&media_type=all (país principal no determinado por API; ads alcanzaron el bloque ES de 9 países)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (sin URL en la API). Snapshots: https://www.facebook.com/ads/library/?id=4648162785468306 · https://www.facebook.com/ads/library/?id=1739879827566240 · https://www.facebook.com/ads/library/?id=1912691616709003
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

### 🎯 Mapas ilustrados y láminas listas para usar (psicología/Lacan 85 mapas, técnicas proyectivas, electrocardiograma 80 láminas, checklist de inspector, juegos sin pantallas) — Listo para Usar · `fichas-tecnicas/manuales-visuales-listo-para-usar` (nodo nuevo, apareció por huella el 2026-12-24) · 2026-12-24 · sesión ES (mañana)
- **Qué es:** fábrica de PDFs visuales por tema («Lacan en 85 mapas ilustrados», «Técnicas proyectivas, claras y con dibujos», «Todo el electro en 80 láminas», «120 juegos sin pantallas, por edad», «Para que tu equipo sepa lo que pide el inspector»). Precio y entregable no visibles por API (moneda del ad: USD; hay creativos de Lacan en francés).
- **Por qué es ganador:** cohorte 7+ **18 / 50 activos** de un solo page_id (piso: la API estima 106) · el más viejo visible ~12 días y sigue activo · ningún SKU suelto ≥10 (inspector 8, Lacan 6, técnicas proyectivas 4): el ganador es el molde · ≥3 fechas de creación distintas y ads nuevos de 12-22/12-23 (operador vivo: SKUs nuevos «10 minutos por día, jugando») · sin cara en los títulos.
- **Qué hacer:** modelar el molde «mapas/láminas ilustradas por tema» en UN tema con demanda propia (psicología clínica o electro para guardia) · destino: mercado hispano u otro que elijas al revisar · ángulo: «claro y con dibujos». Misma familia de molde que las tarjetas de Fenix/Aula Visual (sin verificar vínculo). Verificar en la PC qué entrega y precio.
- **Ads Library:** MX https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1515025068353280&search_type=page&media_type=all (país principal no determinado por API)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (sin URL en la API). Snapshots: https://www.facebook.com/ads/library/?id=2347633802445889 · https://www.facebook.com/ads/library/?id=1957798408721547 · https://www.facebook.com/ads/library/?id=2441344043377902
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-24):**
- Plantillas Premium (1434763969725651): 7 / 38 con 7+ d, archivos para corte láser «+700.000» / Pack Neón Flex / Mini Yesitos; 4 ads cruzan los 7 d mañana (≈11); mecanismo es archivo para producir objetos y posible material pirata; re-medir 12-26.
- C-Ingeniería (837918803252851, PE): 4 / 17, packs de manuales 3D y Excel de ingeniería a S/ 49-100, 13 SKUs lanzados el 12-23 («Especial Navidad»); re-medir 12-31.
- Guía Visual de Estudio (1356990224155870): 8 / 16 con 7+ d, creativos en BRL/portugués; fuera de mercado, no cuenta.
- Educa Virtual (943911375463323): 0 / 10, kits legales/inmobiliarios del 12-22; re-medir 12-29.
- Molde «Recibe antes de pagar / GRATIS HOY» (Academia Digital, Tu Nueva Versión, Mi pequeño genio, Lectoescritura ya): lanzamientos de hoy, sin cohorte.

ES 2026-12-23 (tarde): nada que pase la vara; se barrió libros estoicismo pdf, Club Libros, Mente estoica y Templanza (por page_ids).

**Señales del día ES (2026-12-23, tarde):**
- Templanza (1295901480275112, PE): oferta «6 mayores genios» sigue viva, 29 / 50 con 7+ d (piso); SKUs nuevos SAMURAI y «TRAUMA con mapas visuales» de hace ~5 d, sin cohorte; re-medir ~12-30.
- Mente estoica (1375445832328328): 50+ ads creados hoy («RECIBELO GRATIS HOY», lead magnet); sin cohorte, re-medir en 7 días.

### 🎯 Pack de plantillas Excel «por 90 MXN» para el pequeño negocio (nómina, aguinaldo, ventas del día, rentabilidad por producto) — Todo Digital MX · `packs-low-ticket/todo-digital-excel-90mxn` (nodo nuevo) · 2026-12-22 · sesión ES (tarde)
- **Qué es:** pack de hojas de cálculo Excel («Todo el pack de Excel por 90 MXN», «La nómina se calcula sola · $90 MXN», «Aguinaldo calculado en 1 minuto», «Mira cuánto te deja cada producto», «Tu venta del día, sumada sola») a precio piso de 90 MXN. Entregable y checkout no visibles por API.
- **Por qué es ganador:** cohorte 7+ **14 / 18 activos** de un solo page_id (los 18 visibles) · el más viejo ~oct-2026 (≈60 días) · 4 ads nuevos del 12-20 («Todo esto en una carpeta»: operador vivo) · cuatro ángulos distintos sobre la misma oferta · 90 MXN en el título (el precio está en el copy).
- **Qué hacer:** modelar tal cual: pack de plantillas Excel de gestión (nómina, aguinaldo, caja diaria, margen por producto) a precio piso · destino: mercado hispano (MX origen) u otro que elijas al revisar · ángulo: «se calcula sola», aguinaldo en diciembre. Verificar en la PC qué entrega y el checkout antes de decidir.
- **Ads Library:** MX https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=916814288184704&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (sin URL en la API). Snapshots: https://www.facebook.com/ads/library/?id=1845807486582459 · https://www.facebook.com/ads/library/?id=3034152430267524 · https://www.facebook.com/ads/library/?id=1864772214710896
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube. País MX inferido por el precio en MXN.

### 🎯 Mapas y guías visuales multi-tema (revisoría fiscal CO, derecho administrativo, monotributo AR) + plantillas «Mis Finanzas en Orden 2027» — Reforma tributaria AR/CO/MX · `contabilidad/kit-contable-guatemala` (fábrica; maduró del 12-09) · 2026-12-22 · sesión ES (tarde)
- **Qué es:** fábrica de PDFs visuales («Guía visual de Revisoría Fiscal en Colombia», «Esquema del Derecho Administrativo», «Tu categoría y tu cuota en 4 pasos», plantillas Excel financieras 2027) con ads en rotación por tema. Precio y entregable no visibles por API.
- **Por qué es ganador:** cohorte 7+ **15 / ≥50 activos** de un solo page_id (piso; est. 97) · el 12-09 medía 0/50, hoy 15: la fábrica maduró y sigue lanzando temas (ads del 12-20/12-21) · ningún SKU suelto ≥10 (Revisoría Fiscal 6, «¿Sabes si tu negocio de verdad gana?» 3, «liquidador 46 horas» 2): el ganador es el molde · comparte creativos con Academia Contable (1118542624667712, 177 est., 0/50 con 7+ d), posible misma red; no se suman.
- **Qué hacer:** modelar el molde «mapa visual por tema» en UN tema con demanda propia (concursos, monotributo) · destino: mercado hispano u otro que elijas al revisar · ángulo: «más de 15 leyes… o un mapa por tema». Verificar en la PC qué entrega y precio.
- **Ads Library:** AR https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1394329377105320&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Snapshots: https://www.facebook.com/ads/library/?id=983200801322757 · https://www.facebook.com/ads/library/?id=1180425251121144
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube. Cohorte multi-SKU: juzgar en la PC si cuenta como una sola oferta. País AR sin confirmar (país principal no separable por API).

**Señales del día ES (2026-12-22, tarde):**
- Digital Store (361980300333428): ≈203 activos, «+80 Guías de Puesta a Punto de la Distribución» y «120 Diagnósticos para Aire Acondicionado Split»; 2 con 7+ d (12-12/12-14), el resto del 12-17 al 12-22; réplica EWN Digital Marketing (373492439188515) del 12-19; re-medir 12-29.
- Kit Contable México (1433393123200580): 14 activos, «29 plantillas de Excel para México», todos del 12-19 al 12-22; 0 con 7+ d; clon Obrakit (755738174283765) 2 ads; re-medir 12-29.
- Academia Contable (1118542624667712): ≈177 activos, mapas/plantillas; 0/50 con 7+ d en la tanda, 3 con 7+ d por keyword; re-medir 12-29.
- JJGACADEMY (102840149245077): «Automatiza tu Anexo RDEP» (Ecuador), 6 ads del 12-15; sin cohorte.
- Autos clásicos: otros modelos/marcas sin operadores de guías (solo concesionarias y herramientas).

ES 2026-12-23: nada que pase la vara; se barrió re-medición por page_id de Serie Oficios (Durlock), Digital Store, Kit Contable México, Digital Academy, Todo Digital, Caso Cero, Reforma tributaria.
- Señal: Serie Oficios (1334674903071850): «Durlock en mapas visuales» 9 / 9 con 7+ d, igual que ayer (1 menos que la vara); re-medir 12-29.
- Señal: Reforma tributaria (1394329377105320): SKU Revisoría Fiscal 8 / 10 con 7+ d (antes 6), sigue sin SKU suelto ≥10; ya tarjeta de la fábrica.
- Señal: Digital Store (361980300333428) 0 / 50 con 7+ d y Caso Cero (1496983690153856) 0 / 50 con 7+ d en la tanda: ambos rotaron los ads viejos (Caso Cero era ≥19/51 el 12-17); re-medir 12-29 con page_ids + keyword de título.
- Señal: Todo Digital (916814288184704) 14 / 22 con 7+ d, 3 ads nuevos del 12-22 con ángulos «taller» y «horas extra»: el operador sigue vivo; Digital Academy 23 / 41 sin cambios.

ES 2026-12-22: nada que pase la vara; se barrió page_ids Fenix Library, page_ids Serie Oficios (+ Durlock, mapas visuales), guía dibujos páginas, mapas visuales oficio.
- Señal: Serie Oficios (1334674903071850): SKU «Durlock en mapas visuales» 9 / 9 con 7+ d (1 menos que la vara); resto multi-oficio repartido; re-medir 12-29.
- Señal: Fenix Library (1455853117614278): 0 con 7+ d, rotó toda la tanda (hidráulica, topografía, redes, Ableton ≤10 c/u).
- Señal: Studio Facile (1514140218449201) y Croquis y Dictamen (1524359420754177): imitadores del molde «explicado con dibujos», todo ≤ 3 d; re-medir 12-29.

ES 2026-12-21 (tarde): nada que pase la vara; se barrió plantillas psicólogos, nutricionistas plantillas, planes alimentación nutrición, Kit Nutri, page_ids Nutri Listo y TodoAprende.
- Señal: Nutri Listo (1431610173366748): 0 / 8 con 7+ d (todo del 12-19/20; el 12-10 era 14/50), rotó la tanda; re-medir 12-28.
- Señal: TodoAprende (1393907173802691): ≥44 / 50 (piso) con 7+ d, ningún SKU ≥10 (urgencias, motos, radiografía 6 c/u); ya tiene tarjeta.
- Señal: Media Center México: «+4.000 archivos de nutrición $99» 2 de 5 con 7+ d; molde ya en bandeja.

### 🎯 Packs de archivos a precio piso por rubro (Revit 5 en 1 + 4 bonos «99 MXN», Mecánica Automotriz, +500.000 diseños sublimación) — Digital Academy MX/AR/BO · `packs-low-ticket/digital-academy` (nodo nuevo) · 2026-12-21 · sesión ES (mañana)
- **Qué es:** fábrica de packs de archivos descargables («Pack Revit 5 en 1 + 4 Bonos», «Pack Full Mecánica Automotriz», «+500.000 diseños para sublimación») a precio piso: 99 MXN, 5900 ARS, Bs 25; cierre «Chatea con nosotros» (WhatsApp/Messenger) y ads de «Oferta de lanzamiento». Entregable y precio real no visibles por API.
- **Por qué es ganador:** cohorte 7+ **23 / 47 activos** de un solo page_id · SKUs: Revit 7, sublimación 5, mecánica 4, chat 6 (ningún SKU suelto ≥10: el ganador es el molde) · el más viejo ~ago-2026 y 24 ads nuevos del 12-18/12-20 (operador vivo) · precios por país (MX/AR/BO) · mismo molde que Media Center México (ya en bandeja).
- **Qué hacer:** modelar el molde «pack + 4-5 bonos a precio piso» en UN rubro con demanda propia · destino: mercado hispano u otro que elijas al revisar · ángulo: oferta de lanzamiento, precio local por país. Verificar en la PC qué entrega (¿archivos con licencia?, ¿pirateados?) antes de decidir.
- **Ads Library:** MX https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=858372700683858&search_type=page&media_type=all
- **Landing:** WA: ficha reconstruida — vende: packs de archivos por rubro · promesa: pack + bonos · precio dicho (piso): 99 MXN / 5900 ARS / Bs 25 · no se sabe: contenido exacto, escalera, teléfono, garantía · escalera: n/e. Snapshots: https://www.facebook.com/ads/library/?id=1250432020756004 · https://www.facebook.com/ads/library/?id=2303326347210233
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube. Cohorte multi-SKU: juzgar en la PC si cuenta como una sola oferta.

**Señales del día ES (2026-12-21, mañana):**
- Educación Digital (1283803901485957, USD): 9 / 24 con 7+ d, «Descarga Ahora»/«Oferta 50%» sin oferta nombrada; a un ad de la vara, re-medir 12-28.
- TeAyudo.Civil (974473182419494, PEN): 12 activos, todos del 12-19, «21-33 plantillas de concreto/suelos/pavimentos a S/29.90»; 0 con 7+ d, re-medir 12-28.
- Editorial Bialu (1423035284232503, PEN): 39 activos del 12-18, «Libro PDF Maestro de Obra / Cuaderno de Excel / Power BI a S/ 10»; 0 con 7+ d, re-medir 12-28.
- MOTOR IQ (1505315205998640, COP): 6 activos del 12-17, «Fórmula 1: La Guía Completa + 2 bonus»; 0 con 7+ d.
- Ideasjugadas (117149811443449, ARS): 2 / 7 con 7+ d, planner 2027 + manuales; sin cohorte.

### 🎯 «54 fichas para consultar» multi-industria (PDF de fichas visuales «paso a paso») — Aprende con Guias Profesionales MX · `fichas-tecnicas/aprende-con-guias-profesionales` · 2026-12-19 · sesión ES (tarde)
- **Qué es:** fábrica de packs de «50-54 fichas para consultar» / «100 ejercicios resueltos paso a paso» por tema (contabilidad, JavaScript, Linux, contratos de obra, sensores, aeronáutica, DBT…), en MXN. Página sin persona; precio y formato (PDF) no visibles por API.
- **Por qué es ganador:** cohorte 7+ **≥27 / 50 activos** (est. 189; piso, la API no pagina) de un solo page_id · creados en decenas de fechas distintas, el más viejo hace ~13 d y 12-13 d de operación continua, ≥1 creado hoy (operador vivo) · el molde repite en los SKUs, pero **ningún SKU suelto llega a 10** (cocina molecular ≈4, ejercicios resueltos 3, contabilidad 2): el ganador es el molde, no un producto.
- **Qué hacer:** modelar el molde «N fichas para consultar + título en MAYÚSCULAS + tema de nicho» eligiendo UN tema con demanda propia · destino: mercado hispano u otro que elijas al revisar · ángulo: consulta rápida, paso a paso, sin teoría. Verificar en la PC qué entrega, precio y qué SKUs rinden. Nota: «cocina molecular» roza recetarios (excluido); no usar ese tema.
- **Ads Library:** MX https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1380966491766673&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio, checkout o WhatsApp). Snapshots: https://www.facebook.com/ads/library/?id=1094043880331635 · https://www.facebook.com/ads/library/?id=1895107408160034
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube. Cohorte multi-SKU: juzgar en la PC si cuenta como una sola oferta.

**Señales del día ES (2026-12-19, tarde):**
- Tarjetas de Enfermería (1548448715008032, USD): 13 activos, 11 de las últimas 4 d, solo 2 con 7+ d; «100 Tarjetas para consultar en 3 segundos»; no llega a 10, re-medir 12-26.
- TIZA Planeaciones Docentes (1548331911689003, COP): 1 activo (creado hoy); sin cohorte.

ES 2026-12-19: nada que pase la vara; se re-midieron Mundo de Genios, Aula Visual Pro, Edupro México y Everskill (modo C, agenda y operadores vacíos).

**Señales del día ES (2026-12-19, mañana):**
- Mundo de Genios (1253227267869686, COP): subió a ≈17 / 26 con 7+ d (3 tandas «+6.000 personas se inscribieron», una nueva del 12-17 «+6840»); cumple cohorte pero sigue sin identificarse qué vende (el copy habla de «inscribirse»: posible curso) y no hay URL en la API: verificar en la PC antes de pensar en tarjeta.
- Everskill (1170032949535240): 7 / 50 con 7+ d (piso), todas «cajas acústicas / planos de bafles» del 12-11; el pack jurídico AR tiene 0 con 7+ d (de hace <6 d); no llega a 10, re-medir 12-26.
- Aula Visual Pro (1488851590978168, BRL): 38 activos «Manual Visual de Mecánica de Motos · 72 láminas + 3 bonos», todos creados el 12-17: 0 con 7+ d; re-medir 12-24.
- Edupro México (1179269868599208): 8 / 12 con 7+ d, sigue multi-curso a $50 MXN (mecánica, idiomas, barbería: cursos amplios); no llega a 10.

### 🎯 «Las 7 materias de Psicología resumidas para los finales» (PDF de repaso para estudiantes) — Color Studio AR · `educacion/fichas-estudio-derecho-farmacologia` (subeje psicología) · 2026-12-18 · sesión ES (tarde)
- **Qué es:** resumen de las 7 materias de Psicología («Todo para tus finales en un PDF», «305 tarjetas para repasar», «Kit de ingresante 2027»), para estudiar desde el celu. Página sin persona; precio no visible por API.
- **Por qué es ganador:** cohorte 7+ **36 / 40 activos** (est. 42) solo en AR · creado en 10 lotes desde 2026-10-20 (~59 d) hasta 2026-12-12 · creativos distintos de un mismo molde (finales, parciales, ingreso 2027) · un solo operador; no se vio imitador.
- **Qué hacer:** modelar el molde «las N materias de la carrera, resumidas y ordenadas, para rendir el final» · destino: mercado hispano u otro que elijas al revisar · ángulo: finales de diciembre/marzo, repaso en el celular. Verificar si es PDF y el precio.
- **Ads Library:** AR https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1435703229615910&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio, checkout o WhatsApp). Snapshots: https://www.facebook.com/ads/library/?id=1175481588311902 · https://www.facebook.com/ads/library/?id=2682739908850401
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API (delivery start), snapshot no verificado desde la nube.

**Señales del día ES (2026-12-18, tarde):**
- Media Center México (102603028861491): Kit Jurídico 2027 ($99 MXN) maduró, 13 / 13 con 7+ d; ya tiene tarjeta (12-10), sin cambio de veredicto.
- Everskill (1170032949535240): 40 activos, dos ofertas (pack jurídico AR en USD; «1.200 planos de cajas acústicas»); todo de hace <6-7 d, sin cohorte; re-medir 12-26.
- Educarte Digital (103036405526163): «kit de contabilidad» 4 ads de hoy/ayer, sin cohorte.
- Red Aprendia (Guias Practicas Aprendia, Aprende Hoy, Aprende Rapido, etc.): fichas de contabilidad/costos en MXN repartidas en páginas hermanas, ninguna ≥10 sola en esta búsqueda; ya cubierta por aprende-con-guias-profesionales.
- Contabilidad, arquitectura y derecho (abogados): abogados con persona (Dra. Burgos, Legalmente Rubiano) = marca personal, no entran; Formación Práctica ya tiene tarjeta.

### 🎯 «La mente de los 6 mayores genios» (6 libros + cuaderno de regalo) — Templanza PE + Biblioteca Genios AR · `desarrollo-personal/libros-genios-estoicismo` (nodo nuevo) · 2026-12-18 · sesión ES (mañana)
- **Qué es:** pack de «6 libros» de mente/estrategia/estoicismo («La Mente del Estratega · 6 libros + Cuaderno de regalo», «Domina tu Mente: 6 Libros de Sabiduría Estoica»); precio no visible por API. Páginas sin persona en el nombre. Si los libros son PDF encaja; si es físico no: no se sabe.
- **Por qué es ganador:** Templanza PE ≥50 / 56 activos con 7+ d (piso; 31 ads de la oferta «6 mayores genios» en 2 tandas, 11 del SKU estoico) · Biblioteca Genios AR 12 / 25 con 7+ d, 5 fechas de creación · 2 operadores independientes con el mismo molde y título en 2 monedas (PEN, ARS) · ads vivos de hace 3 d (AR) y 10 d (PE).
- **Qué hacer:** modelar el molde «6 libros de los grandes pensadores + cuaderno de regalo» · destino: mercado hispano u otro que elijas al revisar · ángulo: mente estoica/estratega, bono tangible. Verificar primero si es PDF.
- **Ads Library:** PE https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=PE&view_all_page_id=1295901480275112&search_type=page&media_type=all · AR https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1358445110695316&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio, checkout o WhatsApp). Snapshots: https://www.facebook.com/ads/library/?id=1855005075537807 · https://www.facebook.com/ads/library/?id=1147704301571338
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-18, mañana):**
- Mundo de Genios (1253227267869686, COP): 13 / 23 con 7+ d («+6.000 personas se inscribieron», «lectura rápida y memoria»); no se identificó qué vende (curso vs PDF) ni el formato; pasa la vara de cohorte pero no el gate: verificar en la PC.
- Pequeños Detectives (1466123419912346): 2 / 50 con 7+ d (piso, 68 est.), relanzaron 20 ads el 12-12 y 20 hoy; mismo nodo que Caso Cero (misterio imprimible); re-medir en 7 días.
- Misterio imprimible, otros operadores (Guizz Press 8 ads de hace 2 d, Symbol & Path 2, Caso Cerrado Escape Rooms AR 2, Escape Room en casa 3): todos <3 d, sin cohorte.
- Valentina Ríos (1245937505280284): ~9 ads «+3000 ya lo descargaron», ~7 d, página con persona: marca personal, no entra.
- Oratoria/hablar en público en MX/CO/CL/EC/GT: cero con `ALL` pendiente; el bloque ES sin keyword solo trae short-dramas.


ES 2026-12-17 (tarde): nada que pase la vara; se barrió manual mecánica pdf, Beetle Combi guía, liquidación sueldos, plantillas excel contador, libro de caja, mecánica motos láminas, costos emprendedores.

**Señales del día ES (2026-12-17, tarde):**
- Aula Visual Pro (1488851590978168, BRL): 16 activos «Manual Visual de Mecánica de Motos · 72 láminas + 3 bonos», todos creados hace <1 d; sin cohorte, re-medir en 7 días.
- Edupro México (1179269868599208, MXN): «Formación completa en Mecánica por $50», pago único $50; 8 / 12 con 7+ d (resto multi-curso: idiomas, barbería); no llega a 10 y son cursos amplios.
- Club Vocho (1426827740520804): 19 activos, 0 con 7+ d (todos de hace <3 d, creativo «4.9/5»); sin cohorte.
- Contabilidad: Contador Alexander Quevedo (PE, software de planilla) y Excelentemx (MX, «5 talleres grabados $800 Fiscal 2027») con 1 ad cada uno; sin cohorte.

### 🎯 «5 expedientes»: casos de misterio para resolver en pack (juego imprimible/PDF) — CASO CERO · `entretenimiento/juegos-misterio-pdf` · 2026-12-17 · sesión ES (mañana)
- **Qué es:** pack de 5 casos/expedientes de misterio («5 noches de misterio en un solo pack», «un regalo para resolver juntos»); precio piso $11.990 (CLP) · $199 MXN · $35.990 COP. Página sin persona en el nombre. Es entretenimiento, no conocimiento: el dueño decide si encaja.
- **Por qué es ganador:** cohorte 7+ **≥19 / 51 activos** (piso: la API devolvió 50) · ≥8 fechas de creación distintas desde 2026-09-07 hasta el lote de ayer (12-16) · mismo molde repetido en 3 monedas (CL, MX, CO) · un imitador en Bolivia (Mundo digital, «29 libros de misterio por 25 Bs», 2 ads).
- **Qué hacer:** modelar el molde «5 casos por precio de un café, para jugar en grupo» · destino: mercado hispano u otro que elijas al revisar · ángulo: regalo de Navidad / noche de juego en casa. Si es FÍSICO (cartas impresas) habría que pasarlo a PDF imprimible: no se sabe.
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ALL&view_all_page_id=1496983690153856&search_type=page&media_type=all (país principal no determinado por API)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio real, si cierra por checkout o WhatsApp). Snapshot: https://www.facebook.com/ads/library/?id=1197387639520557
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-17, mañana):**
- Lobina MX (730714846796140): 6 / 10 con 7+ d («¿Qué señuelo usar? 2 guías por $150 MXN», pesca); falta 4 para la vara; re-medir en 7 días.
- Camino al Éxito (925191860684653): 8 / 10 pero 8 ads son de hace 4-5 meses y los 2 nuevos de hoy («Por solo $19.900»): posible zombi, no pasa.
- Kits «Mi 2027» (Marcela de MVE Digital, Hoy Sí Planner TDAH, Daily Routine Club, Aura Serena): todo de hoy/ayer, estacional de enero; sin cohorte.
- Academia Belleza Digital (1584332841421210): 0 / 6, todo de hoy («7x1: guía + 6 bonos por $15.000»); sin cohorte.
- Patrones en PDF (1210181845507553): 1 / 10 y es costura (cae en manualidades); Centro de Recursos Digitales (electrodos fisio): 2 / 5.

### 🎯 Resúmenes y mapas para concursos públicos de Colombia (Procuraduría, docente, CGP) — Resúmenes Acelerados, Mapas del Derecho, Mapasyresumenes CO · `educacion/fichas-estudio-derecho-farmacologia` · 2026-12-16 · sesión ES (tarde)
- **Qué es:** PDF de resúmenes/mapas del temario de concursos públicos colombianos («Procuraduría 2027 en 150 páginas», concurso docente, contratación estatal; mapas de laboral, disciplinario y CGP). Precio visible en un operador: COP 31.900 (~USD 8). Páginas sin persona en el nombre.
- **Por qué es ganador:** 3 páginas hermanas con el mismo molde, cada una sobre la vara: Resúmenes Acelerados **≥24 / 28**, Mapas del Derecho **≥18 / 32**, Mapasyresumenes **≥11 / 38** (cohorte 7+ d; tandas desde el 11-20) · ≥3 fechas de creación y ads nuevos en cada una · el molde se repite en 3 operadores.
- **Qué hacer:** modelar «el temario del concurso en 150 páginas, pago único» · destino: mercado hispano (CO primero; Perú ya aparece con «Prueba Nacional desde S/ 24») u otro que elijas al revisar · ángulo: «llegá al examen con el temario ordenado, sin leer 3.000 páginas».
- **Ads Library:** Resúmenes Acelerados https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1450425171489936&search_type=page&media_type=all · Mapas del Derecho https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=1404914672699239&search_type=page&media_type=all · Mapasyresumenes https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=CO&view_all_page_id=234866809700963&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio, si el CTA «QUIERO LOS…» abre WhatsApp/lead o checkout). Snapshots: https://www.facebook.com/ads/library/?id=2092558814735918 · https://www.facebook.com/ads/library/?id=1483952547036602
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube. Las páginas pueden ser una misma fábrica (copy idéntico): ninguna cohorte se suma, cada una pasa de 10 sola. País principal no determinado por API; el filtro CO trae ads de las tres.

**Señales del día ES (2026-12-16, tarde):**
- Cuaderno de Derecho (1426557477213473): 5 / 15 con 7+ d («16 materias de Derecho en tu celular», «800 resúmenes y 800 flashcards», USD); tanda nueva de hoy; re-medir en 7 días.
- Estudio Faro (1218325424707714): 8 / 28 con 7+ d; agencia «Expertos en material para…» (psicólogos, esteticistas, contabilidad, documentos laborales), sin oferta única; seguir.
- Psicología (fichas de trastornos): Psicología en Fichas, Atlas de Psicopatología, Trastornos Mentales, Psicología en Mapas, Tu Vida Organizada, Edu market digital: todo de hoy/ayer, molde «200+ fichas»; sin cohorte, re-medir en 7 días.
- Amo los Resúmenes (104138589198341): 40+ ads de hoy, medicina (apuntes), BRL; sin cohorte.
- TuempleoPublico.co (775793672285354, CO): 3 ads de 8 d «+400 preguntas para ganar el examen»; Concurso Ilustrado Colombia (1432715636601122): ads de hoy; mismo nicho de concursos, sin cohorte.

### 🎯 Manuales y diagramas de autos «sin cuota mensual» (+80.000 manuales para mecánicos) — El Mecánico Automotriz · `mecanica-automotriz/fichas-diagnostico` · 2026-12-16 · sesión ES (mañana)
- **Qué es:** biblioteca digital de manuales y diagramas de fábrica por modelo de auto («busca tu modelo y mira el diagrama», «+80.000 manuales», «sin cuota mensual» = pago único); precio no visible (USD). Página sin persona en el nombre.
- **Por qué es ganador:** cohorte 7+ **≥31 / 89 activos** (piso: la API devolvió 50) · tanda del 12-07 con 9 d de vida, sigue toda activa tras la re-medición del 12-15 que estaba pendiente · 2ª tanda de 12-11 (≈34 ads, 5 d) con otro mensaje («Diagramas para tu taller») · ≥12 títulos distintos (radio, fusibles, instalar estéreo, «tu modelo, listo para el sábado»).
- **Qué hacer:** modelar el molde «todos los diagramas de tu modelo en un solo lugar, pago único» · destino: mercado hispano u otro que elijas al revisar · ángulo: «el diagrama que no está en la caja de herramientas». Ojo: producto parecido a Diagnóstico Certo (OBD2) del 12-07, pero oferta y página distintas.
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ALL&view_all_page_id=1069508576236874&search_type=page&media_type=all (país principal no determinado por API; el filtro MX trae los ads «manual garaje»)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega —PDF o plataforma—, precio, si hay suscripción). Snapshot: https://www.facebook.com/ads/library/?id=1527724839176575
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube. Cohorte creada en 2 tandas (12-07 y 12-11): no hay ads de fechas intermedias, así que el filtro «≥3 fechas distintas» se cumple por ads, no por días.

**Señales del día ES (2026-12-16):**
- Kit Nutri Pro (1539654119224796): 10 / 35 con 7+ d; llega a la vara pero es la misma oferta que la tarjeta Nutri Listo (12-10): va junta con esa tarjeta (2.º operador, prueba de que el molde se replica); mensaje nuevo «360 planes modelo» y «Láminas para pacientes con GLP-1».
- Fenix Library (1455853117614278): oratoria baja de 13 a 9 ads con 7+ d (de 9 activos con «hablar público»); bajó de la vara, la tarjeta del 12-14 queda en 9/9.
- Apex Latino (764341140091396, PE): ≥28 / 34 con «método» (S/ 8), estable; también corre finanzas y humor social, tandas de hoy.
- Media Center México (102603028861491): ≥16 / 41 con 7+ d solo en MX; Kit Jurídico 2027 ($99) con 13 ads de 5 d, madura el 12-18: re-medir.
- Estantería Digital (1428024453721613): 8 / 21 con «derecho» (sociedades, laboral); tanda nueva del 12-15 sobre sucesiones.
- Cuentas Claras (1471543899379249, ES-España): 5 / 14 con 7+ d (pack 7 cuadernos 2027); tanda de test/lead magnet de hace 1,6 d; no llega.

ES 2026-12-15 (tarde): nada que pase la vara; se barrió enfermería fichas, kinesiología guía pdf, apuntes enfermería, Fenix Library, Aprende Profesional.

**Señales del día ES (2026-12-15, tarde):**
- Aprende Profesional (1446593095195719, MX): 1 / 50 (piso, 137 est.) con 7+ d; fábrica multi-SKU («54 fichas para…», «100 ejercicios resueltos») sin SKU ≥10; molde igual a Aprendia / Aprende con Guías.
- Fenix Library (1455853117614278): todo creado en las últimas 48 h (50/50 de <2 d; ITC-BT-52, radiotelefonía de avión, encargado de equipo ≥10 c/u pero sin 7+ d); re-medir en 7 días.
- Atlas de Puntos Gatillo (1629106560276599, kinesiología): 7 ads de ~1,3 d, 120 fichas; no llega a la vara.
- Psicología en Fichas (1540829835773305, «220 fichas DSM-5-TR», USD) y Editorial Bialu (PE, «Farmacología en Fichas a S/ 10»): lanzamientos de hoy, sin cohorte; re-medir en 7 días.

ES 2026-12-15: nada que pase la vara; se barrió TodoAprende (manual visual), Serie Oficios, manual mecánico automotriz, tapizar guía PDF.

**Señales del día ES (2026-12-15):**
- TodoAprende (1393907173802691): 50/50 de 117 (piso), sin SKU ≥10 por título; sin cambios.
- Serie Oficios (1334674903071850): 0/50 con 7+ d, 155 est., rota SKUs; seguir observando.
- El Mecánico Automotriz: re-medición del 12-15 no hecha (falta page_id); `tapizar guía PDF` dio 0 solo con ACTIVE.


### 🎯 «Guías dibujadas de ~55 páginas por oficio y examen» (oratoria, peritaje, luminotecnia, calderas, FTTH) — Fenix Library · `desarrollo-personal/pdfs-s8-peru` (perforación oratoria) · 2026-12-14 · sesión ES (tarde)
- **Qué es:** biblioteca de guías PDF «con dibujos» de 55-59 páginas, una por oficio/examen (hablar en público, peritaje de edificación, luminotecnia, carné de calderas, instalador FTTH, griego II para la PAU). Página de marca genérica, sin persona en los títulos. Moneda USD, temas de España; país principal no identificable por API.
- **Por qué es ganador:** cohorte 7+ **13/13 en oratoria** («Hablar en público: 55 páginas», «con dibujos», «en reuniones»), todos creados ~12-04 (hace 10,4 d; tanda única) · la página tiene ≥5 tandas de creación y ads de hoy (operador vivo), ~1089 est., con un molde repetido en 6+ SKUs.
- **Qué hacer:** modelar el molde «guía dibujada de ~55 páginas + mira la página X antes de presentar» con 1-2 temas (oratoria, oficios) · destino: mercado hispano u otro que elijas al revisar · ángulo: «hojeá las páginas antes de comprar».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ES&view_all_page_id=1455853117614278&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (checkout o WhatsApp, upsells). Snapshots: https://www.facebook.com/ads/library/?id=1187328240314514 · https://www.facebook.com/ads/library/?id=1289525923396459
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

### 🎯 «Fichas y cuadros de estudio de derecho y farmacología» ($19.990 ARS «5 libros de derecho») — Estantería Digital · `salud/materiales-nutricionistas` (vecino: estudio) · 2026-12-14 · sesión ES (tarde)
- **Qué es:** apuntes/fichas en PDF para estudiantes: derecho (laboral, sociedades, penal juvenil, prueba digital, «5 libros por $19.990») y enfermería («farmacología en 62 fichas para imprimir»). Marca genérica, sin persona.
- **Por qué es ganador:** cohorte 7+ **≥18 / 59 activos** (piso, 50 devueltos) · ≥12 fechas de creación de 11-29 a hoy · farmacología sola ya suma 6 con 7+ d; ads de hoy sobre la reforma/ley nueva (operador vivo).
- **Qué hacer:** modelar «fichas por materia + actualizado a la ley nueva» · destino: mercado hispano (otra carrera/país) u otro que elijas al revisar · ángulo: «llegá a la mesa de final con el régimen ordenado».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1428024453721613&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (checkout o WhatsApp, upsells). Snapshots: https://www.facebook.com/ads/library/?id=1694163188974525 · https://www.facebook.com/ads/library/?id=964453706748786
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-14, tarde):**
- Media Center México (page 102603028861491): SKU nuevo «Kit Jurídico 2027 por $99» con 13 ads de hace <2 d; nutrición ~8 de hace 4-5 d; re-medir 12-17.
- Aprendia (familia de páginas «Guías visuales», «Aprende Más», «Guías Técnicas», «Aprende Hoy», MXN): fichas de 49/54 por tema, todo de hace <4 d; misma fábrica que Aprende con Guías Profesionales, varias de pareja (excluido).
- 148 Trampas Mentales (page 1563931123461678): 4 activos, 2 con 7+ d; sin cohorte. Saber Digital (page 605468989316087): 7 ads «Enviar mensaje» de hoy, sin cohorte.
- Oratoria: Apex Latino (PE) sin cambios; EconoCursos, CEOP y Talleres Mogran son cursos en vivo (no pasan el gate).

### 🎯 «PDFs de bolsillo a S/8» (oratoria, hábitos, lectura, mente) — Apex Latino PE · `desarrollo-personal/pdfs-s8-peru` (nodo nuevo) · 2026-12-14 · sesión ES (mañana)
- **Qué es:** biblioteca de manuales/guías PDF a **S/8** (~US$2) en Perú, un SKU por habilidad blanda: oratoria («Habla en público sin nervios», «Nunca más te quedes en blanco»), hábitos («Método japonés de 7 pasos»), lectura, calma mental, abogacía. Página de marca genérica, sin persona en los títulos.
- **Por qué es ganador:** cohorte 7+ **≥29 / 105 activos en PE** (piso) · ≥15 fechas de creación, de hace ~22 d hasta hoy (4 ads nuevos hoy) · el molde «S/8 por habilidad» se repite en 8+ SKUs, el de oratoria solo suma ≈10.
- **Qué hacer:** modelar el molde «PDF de bolsillo a precio piso» con 1-2 habilidades (oratoria, hábitos), sin los SKUs de relaciones (excluidos) · destino: mercado hispano con otra moneda/precio u otro que elijas al revisar · ángulo: «el manual que lees en una tarde por menos que un café».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=PE&view_all_page_id=764341140091396&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (checkout o WhatsApp, upsells). Snapshots: https://www.facebook.com/ads/library/?id=1521410634387826 · https://www.facebook.com/ads/library/?id=1996531591323583
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-14, mañana):**
- Studio Facile (page 1232011766670582, USD/MXN/EUR): 66 activos, libros ilustrados «guía visual / animado + 2 regalos» (aerotermia, AutoCAD, detailing, psiquiatría); 7 con 7+ d confirmados y ~30 de la tanda del 12-08/09 que madura; mezcla Biblia ilustrada (excluido): re-medir 12-16.
- Cancha Lista (page 1441695705702939): 15 ads «500 sesiones de fútbol en PDF» de hace <1,3 d; sin cohorte, re-medir 12-18.
- PDF Digital (page 247705898418163, CLP): 14 ads de packs («Pack psicólogos», «Pack TEL») de hoy; sin cohorte. Valentina Rojas (CL): pack «132 libros» 3/11, compilación de terceros.
- Plano Fuerte (page 1515170665010703): 4 ads «planos de herrería con medidas» de hace <2 d; sin cohorte.

ES 2026-12-13 (domingo): lint de la cola, sin caza; nada que pase la vara. Pendiente a re-medir: Kit Nutri Pro (vence 12-13), El Mecánico Automotriz (12-15).

### 🎯 «200 preguntas para tus sesiones» (kit de psicología imprimible, $16.990 ARS) — Recursos psicología AR · `salud/materiales-nutricionistas` (subeje psicología) · 2026-12-12 · sesión ES (tarde)
- **Qué es:** kit PDF imprimible de 126/200 preguntas para sesiones de psicólogos, a $16.990 ARS (~US$13-17). Página de marca genérica, sin persona en los títulos.
- **Por qué es ganador:** cohorte 7+ **≥35 / 57 activos en AR** (piso) · ≥3 fechas de creación (~11-28, ~11-30, hasta hace 1 d) · un solo mensaje repetido en decenas de creativos · operador vivo.
- **Qué hacer:** modelar tal cual: kit de preguntas/fichas para consulta · destino: mercado hispano (otra moneda/precio) u otro que elijas al revisar · ángulo: «imprimilo hoy y usalo mañana en sesión».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1476152828907399&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (checkout o WhatsApp, upsells). Snapshots: https://www.facebook.com/ads/library/?id=1719511756272251 · https://www.facebook.com/ads/library/?id=2205675293404080
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-12, tarde):**
- Educa Mentes (page 670447516146943): 20 ads «Mega Kit TCC en PDF» todos de hace ~1,7 d; sin cohorte, re-medir 12-15.
- Atril Estudio (page 1282575998279080): ≥25 ads «220 fichas del DSM-5-TR en mapas», de hace 1-4 d; Mentalimon (page 937628419441570, PEN): ≥19 ads TCC/Lacan de hoy; re-medir 12-16.
- Material Premium (page 1244160118784645): 7 ads «+160 recursos consulta infantil» de hace ~1,5 d; sin cohorte.
- Fisioterapia y odontología: solo clínicas y físicos (fascitis plantar); OdontoPocket 1 ad.

ES 2026-12-12 (mañana): nada que pase la vara; se re-midió Kit Nutri Pro, Cuentas Claras, El Mecánico Automotriz, Mecánica sin Secretos.

**Señales del día ES (2026-12-12, mañana):**
- Kit Nutri Pro (page 1539654119224796): 9/33 con 7+ d (9 ads de la tanda del 12-07, hace 7,0 d); a un ad de la vara, misma oferta que Nutri Listo; re-medir 12-13.
- Mecánica sin Secretos (page 1371957812677060, USD): 12/22 con 7+ d, 4 fechas, 10 ads nuevos de hace 1,3 d; sigue sin título/copy en la API: verificar en la PC qué vende y en qué país (posible tarjeta).
- Cuentas Claras (page 1471543899379249, ES-España): 1/22; 16 ads creados hace ~1 d; re-medir 12-14/15.
- El Mecánico Automotriz (page 1069508576236874): 0/50 (est. 93), el más viejo hace 4 d; re-medir 12-15.

ES 2026-12-11 (tarde): nada que pase la vara; se barrió guías de autos clásicos, manual visual TodoAprende, manual taller PDF, restaurar motor.

**Señales del día ES (2026-12-11, tarde):**
- Mecánica sin Secretos (page 1371957812677060, USD): 12/22 con 7+ d, 12 fechas de hace 9-14 d; títulos vacíos, oferta y país no identificables por API: verificar en la PC (posible tarjeta).
- Garage Clásico (AR): 10/46, sin cambios; TodoAprende «manual visual» (MX): 49/49, todo de hace 14-32 d; ya son tarjetas.
- EducaTech (page 696582943532474): 7/30, multi-oferta («pack $5», amparo, avalúos); Estudio Faro (page 1218325424707714): 7/30, «Expertos en…» multi-rubro tipo agencia; sin cohorte.

ES 2026-12-11 (mañana): nada que pase la vara; se barrió Aprende con Guías Profesionales (MX), Serie Oficios, planeaciones docentes pdf, kit enfermería pdf.

**Señales del día ES (2026-12-11, mañana):**
- Aprende con Guías Profesionales (page 1380966491766673, MX): 265 activos, solo 1 con 7+ d en «ejercicios resueltos»; fábrica que rota SKUs cada pocos días, sin cohorte.
- Serie Oficios (page 1334674903071850): 160 activos, todo de hace <2,4 d (refrigeración, aires, cerrajería «desde cero»); madura 12-14, re-medir.
- Tarjetas de Enfermería (page 1548448715008032, USD): 14 ads «100 Tarjetas para consultar en 3 segundos», 1 con 7+ d, 12 de los últimos 4 d; madura ~12-14, re-medir.
- TIZA Planeaciones Docentes (page 1548331911689003, CO): 8 ads, el más viejo hace 5,2 d; sin cohorte, re-medir 12-14.

### 🎯 «Packs a $99 MXN por profesión/oficio» (+25 plantillas Excel, +100 formatos para obra, Kit Jurídico, Kit Psicología, +4.000 archivos de nutrición…) — Media Center México MX · `packs-low-ticket/media-center-mexico` (nodo nuevo) · 2026-12-10 · sesión ES (tarde)
- **Qué es:** biblioteca de packs digitales a «$99» MXN (~US$5) por profesión: plantillas Excel, formatos editables, libros PDF, tests y «cursos en video»; un SKU por rubro (jurídico, psicología, nutrición, obra, emprendedores, marketing). Página de empresa, sin persona en los títulos.
- **Por qué es ganador:** cohorte 7+ **≥ 22 / 107 activos en MX** (piso; 12 solo con «Formatos editables») · ≥ 12 fechas de creación, de hace ~77 d hasta hoy (15 ads nuevos hoy de Kit Jurídico) · molde de precio único repetido en 12+ SKUs · por SKU ninguno llega solo a 10: gana la página.
- **Qué hacer:** modelar el molde «pack $99 por profesión» con 1-2 rubros de plantillas/formatos (no cursos de terceros) · destino: mercado hispano con otra moneda/precio u otro que elijas al revisar · ángulo: «todo listo para usar por menos que un café». Ojo: parte de los packs (libros, cursos, softwares) parece compilación de terceros.
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=102603028861491&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, si es descarga o WhatsApp, upsells). Snapshots: https://www.facebook.com/ads/library/?id=1168162955716956 · https://www.facebook.com/ads/library/?id=1863347008127077
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-10, tarde):**
- Cuentas Claras (page 1471543899379249, ES-España): «Kit del autónomo 2027 · 7 cuadernos + 5 regalos» (modelos 303/130), 22 activos, 0 con 7+ d (el más viejo hace 5,7 d); mismo molde que Andrea MX / Kit Contable AR; madura 12-12, re-medir.
- Kit Nutri Pro (page 1539654119224796): clon de Nutri Listo («+1.600 materiales · 9 módulos», «Pago único · Acceso inmediato»), 0 con 7+ d (el más viejo hace 5,8 d); madura 12-12, re-medir.
- Aprender Creciendo (page 1571342056054397): «88 fichas listas para imprimir» terapia infantil + «210 actividades para aprender a leer», todo de hace ~2 d; sin cohorte, re-medir 12-14.
- Melisa López y Base Digital («Kit Contable 2027 · 7 cuadernos + 8 regalos», USD): apagadas, última tanda de hace ~16-18 d.
- Kinesiología y psicología (fichas/plantillas): sin oferta con cohorte; Mentoría Global («Ingeniería total») es mentoría, no va.

### 🎯 «+1.500 materiales · 7 módulos» (biblioteca de materiales para nutricionistas, acceso inmediato) — Consultorio Nutri Listo · `salud/materiales-nutricionistas` (nodo nuevo) · 2026-12-10 · sesión ES (mañana)
- **Qué es:** paquete de «+1.500 materiales en 7 módulos» para nutricionistas (planes, fichas, plantillas), «pago único · acceso inmediato»; precio no visible (moneda USD). Página sin persona visible en el nombre.
- **Por qué es ganador:** cohorte 7+ **14 / 50** (piso; est. 97 activos) · creados en 6 fechas, el más viejo hace ~14 d y tanda nueva de hoy · 3 mensajes repetidos (23 / 15 / 12 ads) · prueba social «4.7/5 +3400 Nutricionistas».
- **Qué hacer:** modelar el molde «biblioteca de materiales para un oficio» con otra profesión (psicólogos, kinesiólogos, docentes) · destino: mercado hispano u otro que elijas al revisar · ángulo: «todo listo para usar en consulta, pago único».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=ALL&view_all_page_id=1431610173366748&search_type=page&media_type=all (país principal no determinado por API)
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio, si es PDF o plataforma). Snapshot: https://www.facebook.com/ads/library/?id=1149888621020305
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

### 🎯 Guías de reparación por modelo de auto clásico («Aprendé con tu propio 12», Fiat 600…) — Garage Clásico AR · `mecanica-automotriz/guias-autos-clasicos` (nodo nuevo) · 2026-12-10 · sesión ES (mañana)
- **Qué es:** guías/curso por modelo clásico (Renault 12, Fiat 600) para arreglar el propio auto; formato y precio no visibles (moneda ARS). Página sin cara en los títulos.
- **Por qué es ganador:** cohorte 7+ **10 / 27 en AR** (justo en la vara) · 3 fechas de creación, el más viejo hace ~7 d, más nuevo hace 1 d · un título por modelo (molde replicable) · ads de la misma página en otra keyword: 8 más nuevos.
- **Qué hacer:** modelar el molde «tu <modelo> como el primer día» · destino: otro mercado con parque de autos viejos (MX, CO, PE) u otro que elijas al revisar · ángulo: «aprendé con tu propio auto, sin taller».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1522597424260236&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (si es PDF/curso grabado o taller presencial). Snapshot: https://www.facebook.com/ads/library/?id=2029460237719745
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-10, mañana):**
- CMDigital (page 962417550298160): 10 / 50 (piso, est. 64), «Mega Pack Profesor de X 2027» multi-SKU en USD; 9 fechas; pack de plantillas para docentes, volver a medir.
- Biblioteca Digital (page 1263171113555351): 12 / 14 en ARS, «Acceso inmediato ✅»; el copy no dice qué vende: verificar en la PC.
- Lucía Herrera (page 1220751484465091): 15 / 39, «Acceso de por vida desde US$ 5.90»; producto desconocido (nombre de persona; otra página homónima vende «300 recetas fit»): verificar en la PC.
- Aula Digital Pro (page 116125031391407): 19 / 50 piso, WhatsApp «Recíbelo por WhatsApp»; mezcla con recetas, sin oferta única clara.
- La Estantería Digital (page 1041964445671562): 15 / 37, «Lashistas Top» (19) + crochet; mezcla con manualidades; sin oferta única limpia.
- Tips De Vida (page 1280862821781374): 5 / 16 COP; Kit del Tasador (1508033332385268): 0 / 26, todo de menos de 7 días, madura el 12-11, re-medir.

### 🎯 «7 cuadernillos + 5 plantillas de Excel» (kit contable SAT, planillas + cuadernillos de impuestos) — Andrea MX · `contabilidad/kit-contable-guatemala` (hijo MX) · 2026-12-09 · sesión ES (tarde)
- **Qué es:** kit digital «7 cuadernillos + 5 plantillas de Excel» (contabilidad e impuestos México, «Descárgalo ahora»); precio y entrega no visibles (moneda USD en la API). Página «Andrea»: nombre de persona, títulos sin cara visible.
- **Por qué es ganador:** cohorte 7+ **10 / 20 en MX** (justo en la vara) · creados en 4 fechas: hace ~26 d, ~15 d, ~5 d y ~1 d · mismo título repetido ×17 · página viva (tanda nueva de hace 18 h) · mismo molde que el Kit Contable AR de la tarjeta del 12-08.
- **Qué hacer:** modelar el kit tal cual («7 cuadernillos por impuesto + 5 plantillas Excel») · destino: mercado hispano con otro fisco (CO DIAN, PE SUNAT, CL SII) u otro que elijas al revisar · ángulo: «descargalo y completá, sin contador».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1514478781740559&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (si es PDF o físico, precio, y si «Andrea» es marca personal). Snapshots: https://www.facebook.com/ads/library/?id=1473047764985929 · https://www.facebook.com/ads/library/?id=29586865270920285
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-09, tarde):**
- Ebookify (page 530640753468877): «70 casos de contabilidad de México» ×1 ad activo reciente; ya es tarjeta GT.
- CL (SII): Nubox y Bicom son software; PDF Para Pymes y Cartapra 1 ad cada una; sin cohorte.
- ES (España, autónomos/Hacienda): 0 con una keyword; falta barrer con más keywords y `ALL`.

### 🎯 «<Tema>: manual visual» / «guía práctica» (fábrica multi-SKU técnico-sanitaria, PDF) — TodoAprende MX · `fichas-tecnicas/manuales-visuales-todoaprende` (nodo nuevo) · 2026-12-09 · sesión ES (modo C)
- **Qué es:** catálogo de «manuales visuales» y «guías prácticas» por tema (quimioterapia, urgencias, radiografía de tórax, mecánica de motos, análisis de aguas, tableros eléctricos, motores y variadores, ecografía, gestión de proyectos…); formato y precio no visibles (moneda MXN). Sin cara ni marca personal.
- **Por qué es ganador:** cohorte 7+ **≈ 49 / 49 en MX** con «manual visual» (50 / 50 en el bloque ES, piso por tope de API) · creados en ≥ 3 fechas (hace ~11, ~14 y ~18 días) + tanda nueva de hace 6 días (35 ads) · página viva y multi-SKU (~181 activos) · por tema ninguno llega solo a 10 (urgencias ~7, radiografía ~7, motos ~7): gana la página, no un SKU.
- **Qué hacer:** modelar el molde «<tema técnico>: manual visual» probando 3-4 temas con demanda · destino: mercado hispano con landing y precio mayor, u otro que elijas al revisar · ángulo: «el manual visual que no te dieron en la escuela/taller».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1393907173802691&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (qué entrega, precio, si es PDF). Snapshots: https://www.facebook.com/ads/library/?id=1976039223712135 · https://www.facebook.com/ads/library/?id=1664269322103662
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-09, mañana):**
- Manual del Electricista España/Residencial (page 1523299904190973): 0 / 50 (est. 61), el ad más viejo de hace ~5,5 días; ahora «Edición España»; madura desde el 12-10, re-medir.
- El Mecánico Automotriz (page 1069508576236874): 0 / 50 (est. 94), todos de hace ~2,5 días; re-medir el 2026-12-15.
- Reforma tributaria (page 1394329377105320): 0 / 50 (est. 77), el más viejo de hace ~6,7 días; temas nuevos (nómina 2027, plantilla 42 horas, multas ARCA −50 % hasta 18/12); re-medir el 2026-12-15.
- Skills Illustrated (page 1492143260638583): 5 / 35 (solo «Olivar ilustrado»); el resto de hace 2-3 días; no llega.
- Kits Útiles (page 1359780777220772): 6 / 12, sin cambios desde el 12-07; no llega.

### 🎯 Kit Contable Definitivo — Colección Completa (planillas + cuadernillos de impuestos, ~$17.990) — Formación Práctica AR · `contabilidad/kit-contable-guatemala` (hijo AR) · 2026-12-08 · sesión ES (tarde)
- **Qué es:** «Kit Contable Definitivo – Colección Completa» / «Combo Contable»: planillas y modelos contables listos, 7 cuadernillos de impuestos, 333 ejercicios, 9 liquidaciones resueltas, bonos; «todo por $17.990» (moneda local, probable ARS). Página sin cara ni marca personal.
- **Por qué es ganador:** cohorte 7+ **≥ 47 / ≥ 50 en AR** solo del SKU Kit (piso por tope API; la página tiene ≥ 83 activos) · ads creados en ≥ 12 fechas, de hace ~20 días hasta hoy · mismo título repetido ×40+ · moldes secundarios activos (Monotributo, IVA, Ganancias, liquidación de sueldos) · solo AR (0 en los otros 8 países).
- **Qué hacer:** modelar el kit tal cual («planillas listas + cuadernillos por impuesto + casos resueltos + bonos») · destino: mercado hispano con otro fisco (MX SAT, CO DIAN, PE SUNAT, CL SII) u otro que elijas al revisar · ángulo: «abrís, completás y listo».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=AR&view_all_page_id=1314377845092137&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir (si es físico «anillado» o PDF; un ad dice «POV: el Combo Contable anillado»). Snapshots: https://www.facebook.com/ads/library/?id=1699216705266145 · https://www.facebook.com/ads/library/?id=2727566447694445
- Score 2/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-08, tarde):**
- Reforma tributaria (page 1394329377105320, AR/MX/CO): 86 activos, 0 con 7+ días; fábrica de «mapas visuales» multi-tema (monotributo, RESICO, contabilidad gubernamental, causa raíz); re-medir el 2026-12-15.
- Pagá menos impuestos (page 1513277631867614, AR): 13 ads, todos de hoy; sin cohorte.
- Casa Educativa (page 1257584954115808, AR): 2 / 29 (mapas visuales: impuestos, bovinos, sueldo); no llega.
- Skills Illustrated (page 1492143260638583): 5 / 40 («ilustrado + 2 regalos», gobernanza societaria); el grueso es de hace 6 días; re-medir.
- Mapa Contable (page 1657196224137499): 0 / 5, lanzamiento de hace 2 días; Ebookify GT y Mapa Contable comparten el molde «kit contable».

### 🎯 Kit Contable Práctico (70 casos de contabilidad, PDF + Excel) — Ebookify GT · `contabilidad/kit-contable-guatemala` (nodo nuevo) · 2026-12-08 · sesión ES
- **Qué es:** kit digital «70 casos de contabilidad de Guatemala, en PDF + Excel» con calculadoras de aguinaldo, IVA y fechas SAT/IGSS/Declaraguate; cierra «por transferencia», precio no visible. Sin cara ni marca personal.
- **Por qué es ganador:** cohorte 7+ **28 / 33 en GT** (MX 8 / 17) · cohortes a 7·12·22·25·28·31 días + ads creados hoy · título «Kit Contable Práctico Guatemala» repetido ×7 · mismo molde ya localizado a México (SAT) · página multi-SKU (también corre OBD2).
- **Qué hacer:** modelar el kit tal cual («N casos resueltos + calculadoras + fechas del fisco») · destino: mercado hispano con otro fisco (CO DIAN, PE SUNAT, AR AFIP, CL SII) u otro que elijas al revisar · ángulo: «una multa del SAT cuesta más que este kit».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=GT&view_all_page_id=530640753468877&search_type=page&media_type=all · MX: https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=530640753468877&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Snapshots: https://www.facebook.com/ads/library/?id=1116006727906969 · https://www.facebook.com/ads/library/?id=29641816675507205
- Score 1/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-08):**
- Aprende con Guias Profesionales (page 1380966491766673, MX): fábrica de «54 fichas» multi-industria (diésel, A/C, sensores, CVT/DCT, PLC, BMS, naval, minería…), 1765 ads estimados; ninguna oferta automotriz llega a 10 con 7+ días; candidata a nodo propio de fábrica.
- El Mecánico Automotriz (page 1069508576236874): 0 / 92, diagramas y manuales por modelo creados todos ayer; re-medir el 2026-12-15.
- TodoAprende (page 1393907173802691, MX): 10 / 10 «mecánica de motos: manual visual» a ~11 días, pero una sola tanda de creación (no cumple ≥ 3 fechas); re-medir.
- Diagnóstico Certo (OBD2 ya en la tarjeta del 12-07): SKU diésel 4 / 12 (cohorte a 15 días); la cohorte completa sigue invisible por el tope de 50.
- Serie Oficios (page 1334674903071850): fábrica multi-oficio «desde cero / mapas visuales», 138 ads; mecánica del auto 1, motos 0 con 7+ días.
- Car Station, Oficio Automotriz, Manual Do Mecânico: lanzamientos de 1-4 días sin cohorte.

### 🎯 120 fichas de códigos OBD2 (auto-diagnóstico) — Diagnóstico Certo MX · `mecanica-automotriz/fichas-diagnostico` · 2026-12-07 · sesión ES
- **Qué es:** pack de 120 fichas (PDF) de códigos de falla OBD2 con variantes diésel, transmisión y sensores, «desde US$5,90», + 4 bonos. Sin cara ni marca personal en los títulos.
- **Por qué es ganador:** cohorte 7+ ≥ 11 / ~138 activos en MX (≥ 14 / 170 en el bloque ES; piso por tope de API) · cohortes a 8·9·21·28·31·32 días + tandas nuevas de 5-14 ads · ≥ 3 fechas y ads de los últimos 4 días · creativo duplicado ≥ 15 y ≥ 18 veces · mismo molde en EN/IT/FR.
- **Qué hacer:** modelar la oferta tal cual (fichas por código + «señal buena vs. con falla») · destino: mercado hispano con landing y precio mayor, u otro que elijas al revisar · ángulo: «una ficha para cada código, con lo que se cobra».
- **Ads Library:** https://www.facebook.com/ads/library/?active_status=active&ad_type=all&country=MX&view_all_page_id=1298250496706583&search_type=page&media_type=all
- **Landing:** embudo no verificado desde la nube: verificar en la PC antes de decidir. Snapshots: https://www.facebook.com/ads/library/?id=1694520868876153 · https://www.facebook.com/ads/library/?id=1155659930602458
- Score 3/4 · escalera n/e · Decisión: —
- Evidencia: API; snapshot y embudo no verificados desde la nube. Longevidad por API, snapshot no verificado desde la nube.

**Señales del día ES (2026-12-07):**
- Kits Útiles (page 1359780777220772): 6 / 10 en cohorte, kits imprimibles USD 6 + 7 bonos; no llega a la vara, volver a medir.
- Profe Mariel Rodriguez (page 1356242177579570): 5 / 14, apuntes de psicología con «+3 bonos»; juzgar marca personal en la PC.
- Manual del Electricista Residencial (page 1523299904190973): 0 / 37, todo de menos de 6 días, molde «fichas con precio»; re-medir en 7 días.
- Digital Lab (fichas de corte canino) y PyCivil Tech (diseño estructural): lanzamientos de hoy, sin cohorte.
- Molde común «N fichas · USD x · + bonos» en 5 páginas: posible fábrica común (sin verificar).

---

## Revisiones

| Fecha | Tarjetas revisadas | `Idea` | `tirar` | `re-cazar` | `profundizar` | Tasa |
|---|---|---|---|---|---|---|
| | | | | | | |

> Tasa = `Idea` / revisadas. Por debajo de 20 % se sube la vara; por encima de 70 % se baja.

## Histórico (decididas)

| Fecha | Sesión | Producto | Decisión | A dónde fue |
|---|---|---|---|---|
| | | | | |
