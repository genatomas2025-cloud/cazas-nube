# Cola de caza — el árbol de nichos

Fuente de trabajo del programa de caza automatizado ([[automatizar-la-caza-de-winners]]). Cada sesión
(ES) elige de acá **qué** cazar y en **qué modo**, y al terminar actualiza su nodo.

> ⛔ **Regla madre: el cero no descarta.** Un nodo pasa a `descartado-eje` solo después de (a) 4-5
> keywords nativas, (b) un nivel de subnichos perforado (modo B) y (c) `ad_active_status: ALL` mirado.
> Antes de eso vuelve como `superficial`. Los 🔴 los pone **el dueño**, nunca una sesión automática.

## Estados

| Estado | Significa | Qué hace la sesión con él |
|---|---|---|
| `virgen` | nunca se barrió | **prioridad 1** — modo A o B |
| `superficial` | se barrió con pocas keywords o un solo mercado | **prioridad 2** — modo B (perforar) |
| `profundo` | 4+ keywords nativas por mercado, subnichos mirados | solo modo C (operadores/agenda) |
| `ENTRAR` | hay molde y destino; el producto está en el catálogo o en camino | modo C: vigilar la ventana |
| `propio` | producto nuestro vivo en el nicho | modo C: vigilar competidores |
| `descartado-eje` | ese eje, en esos mercados, no da infoproducto modelable | no se toca; los hermanos sí |
| `🔴` | descarte permanente del dueño | no se toca |
| `🟡 <fecha>` | revisable en fecha | modo C cuando llega la fecha |

**Orden de elección:** `virgen` más viejo → `superficial` más viejo → `🟡` vencido. Dentro del mismo
estado, primero el nodo cuyo mercado coincide con la sesión. Una sesión no repite un nodo que otra
sesión tocó en los últimos 7 días.

---

## El árbol

Cargá acá tus nichos. Un nodo por nicho o subnicho (`nicho/subnicho`). Las keywords literales viven en
la página del nicho de tu wiki; acá va el conteo y la fecha. La columna Mercados dice a qué sesión
le toca (ES). Si el árbol está vacío, las sesiones arrancan en modo A (huella) y lo van llenando con
los nichos que emergen.

| Nodo | Padre | Mercados | Estado | Cobertura | Próxima acción |
|---|---|---|---|---|---|
| mecanica-automotriz/fichas-diagnostico | — | ES | profundo | 2026-12-08: 6 keywords nativas × bloque ES + 12 conteos; subejes diésel, transmisión, sensores, diagramas, motos mirados; solo OBD2 (Diagnóstico Certo) con cohorte ≥10 | modo C: re-medir El Mecánico Automotriz (2026-12-15), TodoAprende, Diagnóstico Certo diésel |
| contabilidad/kit-contable-guatemala | — | ES | superficial | 2026-12-08: apareció por barrido OBD2; Ebookify GT 28/33, MX 8/17 | apareció el 2026-12-08; perforar: avatar contador/emprendedor, otros fiscos (DIAN, SUNAT, AFIP, SII), nóminas/aguinaldo · 2026-12-08 tarde: AR perforado (Formación Práctica ≥47/≥50 Kit Contable Definitivo = tarjeta; Reforma tributaria, Casa Educativa, Skills Illustrated, Mapa Contable sin cohorte); CO (DIAN) y PE (SUNAT) sin oferta infoproducto con cohorte; 2026-12-09 tarde: MX perforado (Andrea 10/20 = tarjeta), CL sin cohorte (solo software); falta ES |
| salud/materiales-nutricionistas | — | ES | superficial | 2026-12-10: Nutri Listo 14/50 (piso) | apareció por huella el 2026-12-10; perforar: otras profesiones (psicología, kinesiología), país principal |
| mecanica-automotriz/guias-autos-clasicos | — | ES | superficial | 2026-12-10: Garage Clásico AR 10/27 | apareció por huella el 2026-12-10; perforar: otros modelos/marcas, MX/CO/PE |
| desarrollo-personal/pdfs-s8-peru | — | ES | superficial | 2026-12-14: Apex Latino (764341140091396, PE) ≥29/105; SKUs oratoria ≈10, mente ≈8, hábitos 5, lectura 5 | apareció por huella el 2026-12-14; tarjeta en bandeja; perforar: oratoria/hábitos en otros países (MX, CO, CL), otros operadores de PDF a precio piso |
| packs-low-ticket/digital-academy | — | ES | superficial | 2026-12-21: Digital Academy (858372700683858) ≥23/47; Revit 7, sublimación 5, mecánica 4, chat 6 | apareció por huella el 2026-12-21; tarjeta en bandeja; perforar: qué entrega, SKUs por rubro, otras páginas del molde |
| packs-low-ticket/media-center-mexico | — | ES | virgen | 2026-12-10 tarde: Media Center México (102603028861491, MX) ≥22/107; packs $99 MXN multi-rubro | apareció por perforar; tarjeta en bandeja; perforar: qué entrega, SKUs por rubro, otras páginas del mismo molde |
| educacion/guias-dibujadas-fenix | — | ES | superficial | 2026-12-14: Fenix Library (1455853117614278) oratoria 13/13, ≈1089 est. multi-SKU (peritaje, luminotecnia, calderas, FTTH, griego); tarjeta en bandeja | apareció por perforar oratoria el 2026-12-14; perforar: qué SKU repite ≥10 aparte de oratoria, país principal, precio |
| educacion/fichas-estudio-derecho-farmacologia | — | ES | superficial | 2026-12-14: Estantería Digital (1428024453721613) ≥18/59 (piso); farmacología 6, derecho el resto; tarjeta en bandeja | apareció el 2026-12-14; perforar: otras carreras (psicología, medicina, contabilidad), otros operadores de apuntes en AR/CL/MX |
| entretenimiento/juegos-misterio-pdf | — | ES | superficial | 2026-12-17: Caso Cero (1496983690153856) ≥19/51; imitador Mundo digital BO 2 ads | apareció por huella el 2026-12-17; tarjeta en bandeja; perforar: país principal, otros operadores de casos/expedientes, precio y entrega |
| desarrollo-personal/libros-genios-estoicismo | — | ES | superficial | 2026-12-18: Templanza (1295901480275112, PE) ≥50/56, 31 ads «6 mayores genios»; Biblioteca Genios (1358445110695316, AR) 12/25; Mundo de Genios (COP) 13/23 sin identificar | apareció por huella el 2026-12-18; tarjeta en bandeja; perforar: ¿PDF o físico?, precio, otros operadores (Club Libros VIP PE, OASIS Digital BO), SKUs hermanos (estoicismo, partituras) |
| fichas-tecnicas/aprende-con-guias-profesionales | — | ES | superficial | 2026-12-19: ≥27/50 con 7+ d (est. 189 activos), molde «N fichas para consultar»; SKUs ≤4 c/u; tarjeta en bandeja · 2026-12-08: 1 página (1380966491766673, MX), ~1765 ads, fábrica multi-industria | mapear catálogo por ofertas; buscar cuál repite ≥10 con 7+ días |
| fichas-tecnicas/manuales-visuales-todoaprende | — | ES | virgen | 2026-12-09: TodoAprende (1393907173802691, MX) 15/50 solo con page_ids; «manual visual» ≈49/49 MX; fábrica multi-SKU técnico-sanitaria | apareció el 2026-12-09 (modo C); tarjeta en bandeja; perforar: cuál SKU (urgencias, radiografía, motos) repite ≥10 y precio/entrega por landing |
| oficios/serie-oficios | — | ES | superficial | 2026-12-08: 1 página (1334674903071850), 138 ads, multi-oficio | observar; ninguna oferta con ≥10 y 7+ días |
| packs-low-ticket/todo-digital-excel-90mxn | — | ES | superficial | 2026-12-22: Todo Digital (916814288184704) 14/18, pack Excel «90 MXN» (nómina, aguinaldo, ventas, margen); tarjeta en bandeja | apareció por perforar contabilidad el 2026-12-22; perforar: país principal, qué entrega, otros operadores de packs Excel a precio piso |
| recetarios | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| neurokits | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| actividades-para-personas-mayores | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| manualidades | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| relaciones | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |
| religion | — | todas | 🔴 | — | **EXCLUIDO por el dueño en la instalación: no se busca, no se perfora, no se agrega como hijo** |

---

## Trampas de keyword (no se repiten)

Cada sesión la lee antes de generar keywords y **agrega** las que descubre.

| Keyword / patrón | Por qué falla | Qué usar |
|---|---|---|
| `book` `novel` `read` (EN) | short-dramas (cientos de miles de resultados) | entregable + tema |
| `Google Sheets` / `sheets` | short-dramas | pares: `spreadsheet template`, `planilha controle` |
| keywords idénticas en ES/IT/PT (`farmacologia`, `peptide`, `dietoterapia`) | el mercado parece 3-8× más grande | la palabra que **no** se comparte; leer el idioma de cada creativo |
| siglas cortas (`EKG`) | spam de webnovelas | frase de 3+ palabras |
| préstamos del inglés (`barista`, `latte art`, `Meal Prep`) | traen anunciantes de otros países | la palabra nativa |
| keywords amplias en nichos de churn | solo devuelven las últimas 48 h | **angosto para ver la cola** |
| frases largas en `search_terms` | el matcher es **AND por token** | pares de palabras |
| huellas anchas en 🇧🇷 (`acesso imediato`, `apostila`, `kiwify`, precios) | decenas de miles de ads, los 50 primeros son de hoy: sirven para leer nombres de página, no para medir | barrer → anotar ~30 páginas → contar cada una con `page_ids` + `countries`; rinden `guia prático pdf`, `planilha pronta`, `ebook completo`, `material digital` |
| bloque `es` sin BO / EC / GT | subcuenta a los operadores andinos | `countries: ["MX","CO","AR","PE","CL","BO","EC","GT","ES"]` |
| `ad_creation_time` viejo sin impresiones | ads zombis | abrir el snapshot: «isn't in the Ad Library / no impressions» no cuenta |
| follow ads («Visit Instagram profile») | infl an la longevidad | la longevidad se lee **sobre el ad que vende** |
| `pack bonos acceso inmediato` / `mini curso grabado plantillas` en el bloque ES | 893 est. de ads de hoy / 0 (AND por token) | `plantillas excel pdf` y `planner imprimible` rinden nombres; medir con `page_ids` |
| `limit: 50` que devuelve 50 ads de hoy | cohorte truncada | reportar como piso, repetir con `page_ids` + `countries` |
| snapshot sin espera | `get_page_text` devuelve solo el encabezado | `wait` 4 s antes de leer |
| landing de operador 🇧🇷 | geo-redirige por idioma | el precio del mercado cazado se mira desde el checkout |
| página que devuelve **0 con `ALL`** | no está pausada: ya no existe | anotarla como desaparecida |
| `hotmart` en el bloque ES | ~50 ads creados hoy, cohorte invisible | sirve para nombres de página; medir con `page_ids` |
| ads de una misma página en ES/EN/IT/FR | inflan la cohorte | contar solo títulos en español |
| `códigos OBD2`, `manual taller motos`, `transmisión automática manual` (ES) | traen scanners, herramientas y concesionarias (ecommerce / autos usados) | `fichas` + materia, `caja automática PDF`; leer el título del creativo |
| `page_ids` sin keyword en páginas grandes | solo devuelve los 50 más recientes (cohorte invisible) | `page_ids` + keyword angosta del título para ver la cola |
| `page_ids` solo en una fábrica multi-SKU grande (TodoAprende) | devuelve los 50 más nuevos: 15/50 contra 50/50 real | `page_ids` + la frase del título («manual visual») para ver la cola |
| `S/ 9` y `plantillas editables` en el bloque ES | `S/ 9` ≈ 1,1 M (retail en inglés); `plantillas editables` lo domina un anunciante de 40 ads de hoy | entregable + tema; `page_ids` para medir |
| `materiales consulta pago único` en el bloque ES | 348 resultados, mezcla de packs, mentorías y clínicas | sirve para nombres de página; medir con `page_ids` + keyword angosta del título |
| `kit psicología pdf` en el bloque ES | mezcla Media Center, TCC en italiano y páginas de hoy | `page_ids` y contar por país: el filtro de país sí separa cuando el operador es de un solo país (AR=57, CL=0) |
| `page_ids` solo en Media Center México (107 activos) | devuelve los 50 más nuevos: 0 con 7+ d contra ≥22 real | `page_ids` + keyword del título (`Formatos editables`, `Libros pdf`, `Kit psicología`) |
| `guía reparación clásico`, `autos clásicos manual`, `restaurar motor guía` en el bloque ES | autos usados, concesionarias y páginas francesas (EUR) | nombre del modelo + `como el primer día`; `page_ids` |
| `page_ids` + subconjunto de países (Mecánica sin Secretos) | devuelve los mismos ads: el filtro de país no separa países | no sirve para saber el país; verificar en la PC |
| `pdf descarga inmediata` en el bloque ES | 50 ads de las últimas 4 d (3098 est.), cohorte invisible | sirve para nombres; medir con `page_ids` + keyword angosta (`método`, `guía`, `mente`) |
| `manual mecánico automotriz` en el bloque ES | short-dramas y concesionarias (591 est.) | `fichas` + materia; `page_ids` |
| `apuntes medicina pdf` en el bloque ES | 105 est., dominado por Amo los Resúmenes (40+ ads de hoy, BRL) | `page_ids` + keyword de título; `resúmenes concurso <examen>` con `countries: ["CO"]` sí es angosta |
| `page_ids` solo en Apex Latino (105 activos) | devuelve los 50 más nuevos: 0 con 7+ d | `page_ids` + keyword de títulos viejos (`método`, `mente`) |
| `oratoria pdf` en el bloque ES | cursos en vivo/presenciales (CEOP, Mogran, ICDP) mezclados con PDFs; tanda de 12 ads de hoy | `page_ids` + `hablar público`; leer el título del creativo |
| `hábitos guía pdf` en el bloque ES | todo suplementos/salud y fábricas de hoy (Aprendia, 148 Trampas) | `page_ids` + keyword de título |
| `enfermería fichas` / `apuntes enfermería` en el bloque ES | short-dramas (16 418 est.), novelas y fábricas de hoy | `page_ids` + keyword de título; `kinesiología guía pdf` sí es angosta (12 est.) |
| `page_ids` solo en El Mecánico Automotriz (89 activos) | devuelve los 50 más nuevos: 0/50 con 7+ d el 12-12 contra ≥31 real | `page_ids` + `diagrama auto` (trae la tanda vieja del 12-07) |
| `pdf COP`, `guía MXN`, `planner digital` en el bloque ES | 50 ads de hoy (574, 2751, 546 est.), cohorte invisible; `mini curso grabado` solo 12 est. | sirven para nombres; medir con `page_ids`; `expedientes misterio pdf` es angosta (48 est.) |
| `manual mecánica pdf` en el bloque ES | Sofía Ramírez (persona, ads de niños) y tandas de hoy ocupan los 50 primeros | `page_ids` + keyword de título |
| un whale migra de página sin apagar el negocio | contar solo la página madre lo da por muerto | contar también las páginas hermanas de su ficha |
| `hablar público guía` en el bloque ES | 269 est. dominados por short-dramas («La Emperatriz Lamentó Perderme») | `page_ids` + keyword de título; `oratoria guía pdf` en MX/CO/CL/EC/GT = 0 |
| `casos misterio imprimir` en el bloque ES | mezcla Caso Cero, Guizz Press, Pequeños Detectives y «Detectives Bíblicos» (religión, se ignora) | `page_ids` + keyword de título |
| `guía dibujos páginas` en el bloque ES | 622 est. mezclados con fábricas de hoy (Aprendia, Velas, Daniela Morales) | `page_ids` + keyword de título |
| `page_ids` solo en Digital Store (203) o Academia Contable (177) | 50 más nuevos: 0 con 7+ d | `page_ids` + keyword de título (`distribución`, `plantilla`) |
| `aguinaldo plantilla` / `nómina plantilla excel` en el bloque ES | reclutamiento, RRHH y software de nómina (CONTPAQi, Buk, Nomilinea) | `page_ids` de los operadores de Excel |
| `libros estoicismo pdf` / `Club Libros` en el bloque ES | una página (Mente estoica) con 50 ads de hoy / short-dramas, librerías y clubes de inglés | `page_ids` + keyword de título; nombres de PDF por `page_ids` de Templanza |
| `page_ids` solo en Caso Cero (92 est.) | 50 más nuevos: 0 con 7+ d el 12-23 contra ≥19/51 el 12-17 | `page_ids` + keyword de título (`misterio`, `expedientes`) |
| `page_ids` solo en Serie Oficios (139 activos) | 50 más nuevos: 0 con 7+ d; la cola vieja no se ve | `page_ids` + keyword del SKU (`Durlock`): 9/9 con 7+ d |
| `fichas psicología` en el bloque ES (no mostró a Color Studio) | solo trae kits de consulta | `resúmenes psicología pdf` trae a Color Studio; `page_ids` + `countries:["AR"]` separa operadores de un solo país (AR=42, resto=0) |

## Operadores a seguir (modo C)

Fábricas multi-SKU y whales que muestran el próximo producto antes de que aparezca por keyword. Se
enumeran con `page_ids` + `countries`, siempre con el país. Cadencia: quincenal salvo que diga otra cosa.

| Operador | page_id | País | Por qué se lo sigue |
|---|---|---|---|
| | | | |

## Rotación vigente

| Día | ES |
|---|---|
| Lunes | A huella |
| Martes | B perforar |
| Miércoles | C operadores |
| Jueves | A huella |
| Viernes | B perforar |
| Sábado | C agenda |
| Domingo | lint de la cola |

La corrida de la tarde siempre es **B perforar** (`cazas/nube/NUBE.md` §5).

## Bitácora de la cola

Una línea por sesión, la más nueva arriba. La sesión la escribe **antes** de cazar (con «en curso») y
la completa al terminar.

| Fecha | Sesión | Modo | Nodo | Keywords corridas | Resultado | Nodo queda en |
|---|---|---|---|---|---|---|
| 2027-01-02 | ES (nube, mañana) | C agenda (sábado; tabla y agenda vacías: re-mediciones de señales) | Templanza, C-Ingeniería, Plantillas Premium, Educa Virtual, Mente estoica, Serie Oficios, Tu Solucion Digital, Listo para Usar | 8 conteos por page_id × 9 países (+ Durlock) | 0 tarjetas; 8 señales (Templanza 18/18 pero 2 fechas de creación; Plantillas Premium 9/30; Listo para Usar ≥40/50 refuerza tarjeta; Tu Solucion Digital 5/50 rotó) | sin cambio de estado; re-medir Templanza, C-Ingeniería y Tu Solucion Digital 01-09 |
| 2026-12-24 | ES (nube, mañana) | A huella (jueves) | — | guía pdf acceso inmediato · plantillas editables pdf · hotmart método paso a paso · te lo envío por WhatsApp pdf · mini curso grabado (+8 conteos por page_id) | 2 tarjetas (Tu Solucion Digital 18/44; Listo para Usar 18/50); 5 señales (Plantillas Premium 7/38 re-medir 12-26; C-Ingeniería PE 4/17). Nodos nuevos: packs-low-ticket/papeleria-imprimible-tu-solucion y fichas-tecnicas/manuales-visuales-listo-para-usar (superficial). Trampas: huellas con «pdf/acceso inmediato» se llenan de ads del día | A huella: sin nodo |
| 2026-12-23 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora desarrollo-personal/libros-genios-estoicismo otros operadores) | desarrollo-personal/libros-genios-estoicismo | libros estoicismo pdf · Club Libros · page_ids Mente estoica (estoica) · page_ids Templanza (libros) | 0 tarjetas; 3 señales (Templanza 29/50 con 7+ d, piso, SKUs nuevos SAMURAI/TRAUMA de hace ~5 d; Mente estoica 50+ ads de hoy, lead magnet gratis) | libros-genios-estoicismo: superficial (re-medir Templanza SKUs 12-30) |
| 2026-12-23 | ES (nube, mañana) | C operadores (tabla y agenda vacías: re-mediciones de señales del 12-21/12-22) | Serie Oficios (Durlock), Digital Store, Kit Contable México, Digital Academy, Todo Digital | 7 conteos por page_id × 9 países (+ Durlock, guías, Revisoría) | 0 tarjetas; 4 señales (Serie Oficios Durlock 9/9 igual; Reforma tributaria Revisoría 8/10; Digital Store 0/50 y Caso Cero 0/50 rotaron) | serie-oficios: superficial (Durlock 9/9, re-medir 12-29); resto sin cambio de estado |
| 2026-12-22 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora contabilidad/kit-contable-guatemala avatares/nómina y mecanica-automotriz/guias-autos-clasicos otros modelos) | kit-contable + guias-autos-clasicos | aguinaldo plantilla · nómina plantilla excel · manual Renault guía · puesta a punto distribución (+6 conteos por page_id) | 2 tarjetas (Todo Digital MX 14/18; Reforma tributaria ≥15/50); 5 señales | kit-contable: superficial (fábricas Reforma tributaria y Todo Digital con cohorte; Academia Contable y Kit Contable México sin); guias-autos-clasicos: superficial (otros modelos sin operadores) |
| 2026-12-22 | ES (nube, mañana) | B perforar (nodos libres >7 días: oficios/serie-oficios y educacion/guias-dibujadas-fenix) | serie-oficios + fenix | page_ids Fenix · page_ids Serie Oficios (+ Durlock, mapas visuales) · guía dibujos páginas · mapas visuales oficio | 0 tarjetas; 3 señales (Serie Oficios Durlock 9/9; Fenix 0 con 7+ d) | serie-oficios: superficial (Durlock 9/9, re-medir 12-29); fenix: superficial (rotó) |
| 2026-12-21 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora salud/materiales-nutricionistas y fichas-tecnicas/manuales-visuales-todoaprende) | nutricionistas + todoaprende | plantillas psicólogos pdf · nutricionistas plantillas pacientes · planes alimentación editables nutrición · Kit Nutri (+2 conteos por page_id) | 0 tarjetas; 3 señales (Nutri Listo 0/8, rotó la tanda; TodoAprende ≥44/50 sin SKU ≥10) | nutricionistas: superficial (sin cohorte; psicología sin oferta); todoaprende: virgen sin cambios |
| 2026-12-21 | ES (nube, mañana) | A huella | — | plantillas excel pdf · planner imprimible · guía completa pdf descargá · pack bonos acceso inmediato · mini curso grabado plantillas (0) (+9 conteos por page_id) | 1 tarjeta (Digital Academy MX/AR/BO 23/47); 5 señales | nodo nuevo packs-low-ticket/digital-academy: superficial |
| 2026-12-20 | ES (nube, tarde) | lint de la cola (domingo, sin caza) | todos los nodos ES | — | 0 tarjetas; ningún nodo >30 días, ningún 🟡 vencido, agenda y re-mediciones sin fecha cumplida; repite el lint de la mañana | nodos sin cambio de estado |
| 2026-12-20 | ES (nube, mañana) | lint de la cola | todos los nodos ES | — (domingo, sin caza) | 0 tarjetas; ningún nodo >30 días, ningún 🟡 vencido, agenda vacía; media-center-mexico figura virgen aunque se perforó el 12-18 | nodos sin cambio de estado |
| 2026-12-19 | ES (nube, tarde) | B perforar (nodo libre >7 días: fichas-tecnicas/aprende-con-guias-profesionales, último toque 12-11) | aprende-con-guias-profesionales | page_ids Aprende con Guias (guía profesional · paso a paso) · page_ids Tarjetas de Enfermería · page_ids TIZA | 1 tarjeta (Aprende con Guias MX ≥27/50, molde multi-SKU); 2 señales | aprende-con-guias: superficial (madura: 1→≥27 con 7+ d en 8 d; ningún SKU ≥10; perforar SKUs sin título y precio en la PC) |
| 2026-12-19 | ES (nube, mañana) | C agenda (agenda y operadores vacíos: re-mediciones de señales) | señales previas (Mundo de Genios, Aula Visual Pro, Edupro México, Everskill) | 4 conteos por page_id × 9 países | 0 tarjetas; 4 señales (Mundo de Genios ≈17/26 sin oferta identificada) | libros-genios-estoicismo: superficial (Mundo de Genios pendiente de verificar en PC); resto sin cambio |
| 2026-12-18 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora packs-low-ticket/media-center-mexico y educacion/fichas-estudio-derecho-farmacologia) | media-center-mexico + fichas-estudio | page_ids Media Center (Libros pdf, Formatos editables) · apuntes contabilidad pdf (0) · resúmenes arquitectura pdf · kit jurídico formatos · modelos de escritos abogados pdf · fichas contabilidad estudiantes · resúmenes psicología pdf · resumen finales psicología PDF (+4 conteos por page_id) | 1 tarjeta (Color Studio AR 36/40); 5 señales | media-center-mexico: superficial (Kit Jurídico 13/13 maduró); fichas-estudio: superficial (psicología AR con cohorte; contabilidad/arquitectura sin) |
| 2026-12-18 | ES (nube, mañana) | B perforar (ningún nodo libre >7 días: se perfora desarrollo-personal/pdfs-s8-peru en otros países y entretenimiento/juegos-misterio-pdf otros operadores) | pdfs-s8-peru + juegos-misterio-pdf | escape room imprimible · juego detective pdf · casos misterio imprimir · hablar público guía · oratoria guía pdf (0) · lectura rápida pdf · genios libros pdf (+5 conteos por page_id) | 1 tarjeta (Templanza PE ≥50/56 + Biblioteca Genios AR 12/25); 5 señales | pdfs-s8-peru: superficial (oratoria otros países sin oferta); juegos-misterio-pdf: superficial (otros operadores <3 d, Pequeños Detectives 2/50); nodo nuevo libros-genios-estoicismo: superficial |
| 2026-12-17 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora mecanica-automotriz/guias-autos-clasicos y contabilidad/kit-contable-guatemala) | guias-autos-clasicos + kit-contable | manual mecánica pdf · Beetle Combi guía (0) · liquidación sueldos plantilla · contador emprendedor plantillas excel · libro de caja plantilla · mecánica motos pdf láminas · costos emprendedores plantilla pdf (+4 conteos por page_id) | 0 tarjetas; 4 señales | guias-autos-clasicos: superficial (Club Vocho 0 con 7+ d; sin otros operadores); kit-contable: superficial (nada nuevo en MX/PE/CO) |
| 2026-12-17 | ES (nube, mañana) | A huella | — | pdf COP · guía MXN · planner digital · mini curso grabado · expedientes misterio pdf (+6 conteos por page_id) | 1 tarjeta (Caso Cero ≥19/51); 5 señales | nodo nuevo entretenimiento/juegos-misterio-pdf: superficial |
| 2026-12-16 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora educacion/fichas-estudio-derecho-farmacologia, otras carreras) | educacion/fichas-estudio-derecho-farmacologia | apuntes medicina pdf · resúmenes derecho pdf · fichas psicología · resúmenes concurso procuraduría (CO) (+7 conteos por page_id) | 1 tarjeta (concursos CO: Resúmenes Acelerados ≥24/28, Mapas del Derecho ≥18/32, Mapasyresumenes ≥11/38); 5 señales | fichas-estudio: superficial (derecho/concursos CO con cohorte; medicina y psicología sin cohorte; falta concursos PE/CL/MX) |
| 2026-12-16 | ES (nube, mañana) | C operadores (tabla vacía: re-mediciones de señales) | El Mecánico Automotriz, Kit Nutri Pro, Cuentas Claras, Fenix Library, Apex Latino, Media Center, Estantería Digital | 9 conteos por page_id (+ keywords de título: manual garaje, diagrama auto, hablar público, método, Formatos editables, derecho) | 1 tarjeta (El Mecánico Automotriz ≥31/89); 6 señales | fichas-diagnostico: profundo (El Mecánico con cohorte ≥31, tarjeta); el resto sin cambio de estado |
| 2026-12-15 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora salud/materiales-nutricionistas subejes enfermería/kinesiología y educacion/guias-dibujadas-fenix SKUs) | enfermería fichas · kinesiología guía pdf · apuntes enfermería (ALL) · page_ids Fenix Library · page_ids Aprende Profesional | 0 tarjetas; 4 señales | salud/materiales-nutricionistas: superficial (enfermería y kinesiología sin cohorte); guias-dibujadas-fenix: superficial (todo <2 d) |
| 2026-12-15 | ES (nube, mañana) | B perforar (ningún nodo libre >7 días: se perfora fichas-tecnicas/manuales-visuales-todoaprende y oficios/serie-oficios + re-medición El Mecánico Automotriz) | todoaprende + serie-oficios | manual visual (page_ids) · page_ids Serie Oficios · manual mecánico automotriz · tapizar guía PDF | 0 tarjetas; 3 señales | todoaprende: virgen sin cambios (50/50 piso, ningún SKU ≥10); serie-oficios: observar (0/50 con 7+ d) |
| 2026-12-14 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora packs-low-ticket/media-center-mexico y desarrollo-personal/pdfs-s8-peru) | media-center-mexico + pdfs-s8-peru | oratoria pdf · hábitos guía pdf · Formatos editables (page_ids MX) · hablar público (page_ids) · fichas farmacología (page_ids) (+3 conteos por page_id) | 2 tarjetas (Fenix Library 13/13 oratoria; Estantería Digital ≥18/59); 4 señales | pdfs-s8-peru: superficial (oratoria otro operador: Fenix; hábitos sin cohorte); media-center-mexico: virgen→superficial (Kit Jurídico 13 de <2 d) |
| 2026-12-14 | ES (nube, mañana) | A huella | — | pdf descarga inmediata (+11 conteos por page_id con S/8 · guía · método · mente · libro · animado) | 1 tarjeta (Apex Latino PE, ≥29/105); 4 señales | nodo nuevo desarrollo-personal/pdfs-s8-peru: superficial |
| 2026-12-13 | ES (nube, mañana) | lint de la cola | todos los nodos ES | — (domingo, sin caza) | 0 tarjetas; ningún nodo >30 días, ningún 🟡 vencido; re-mediciones: Kit Nutri Pro vence hoy 12-13, El Mecánico Automotriz 12-15 | nodos sin cambio de estado |
| 2026-12-12 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora salud/materiales-nutricionistas, subeje psicología/odontología/fisio) | salud/materiales-nutricionistas | plantillas fisioterapia · kit odontología pdf · kit psicología pdf (+7 conteos por page_id) | 1 tarjeta (Recursos psicología AR, ≥35/57); 4 señales | salud/materiales-nutricionistas: superficial (psicología AR con cohorte; fisio y odonto sin infoproducto; falta kinesiología/enfermería por país) |
| 2026-12-12 | ES (nube, mañana) | C agenda (re-mediciones) | Cuentas Claras, Kit Nutri Pro, El Mecánico Automotriz, Mecánica sin Secretos | 4 conteos por page_id × 9 países (+2 por subconjunto de país) | 0 tarjetas; 4 señales: Kit Nutri Pro 9/33, Mecánica sin Secretos 12/22 sin oferta identificable | nodos sin cambio de estado; Kit Nutri Pro re-medir 12-13 |
| 2026-12-11 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora mecanica-automotriz/guias-autos-clasicos y fichas-tecnicas/manuales-visuales-todoaprende) | guias-autos-clasicos + manuales-todoaprende | guía reparación clásico · autos clásicos manual · Vocho mecánica guía · manual taller PDF · restaurar motor guía (+6 conteos por page_id) | 0 tarjetas; 3 señales | guias-autos-clasicos: sin otros operadores ES (Garage Clásico AR 10/46 único); todoaprende: 49/49 sin cambios |
| 2026-12-11 | ES (nube, mañana) | B perforar (ningún nodo libre >7 días: se perfora fichas-tecnicas/aprende-con-guias-profesionales y serie-oficios) | fichas-tecnicas/aprende-con-guias-profesionales + oficios/serie-oficios | page_ids Aprende con Guías (+2 keywords) · page_ids Serie Oficios · planeaciones docentes pdf · kit enfermería pdf | 0 tarjetas; 4 señales | aprende-con-guias: virgen→superficial (≈1 con 7+ d, rota SKUs cada pocos días); serie-oficios: observar (50/50 de <2,4 d) |
| 2026-12-10 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora contabilidad ES-España y salud/materiales-nutricionistas) | contabilidad/kit-contable-guatemala + salud/materiales-nutricionistas | autónomos modelo 303 · contabilidad plantillas excel · declaración renta plantillas · kit autónomo facturas · nutricionistas plantillas pdf · psicólogos plantillas pdf · kinesiólogos fichas · materiales consulta pago único (+9 conteos por page_id) | 1 tarjeta (Media Center México MX, ≥22/107); 5 señales | contabilidad: ES perforado (Cuentas Claras 0 con 7+ d, re-medir 12-12); nutricionistas: superficial (clones Kit Nutri Pro, Aprender Creciendo, sin cohorte) |
| 2026-12-10 | ES (nube, mañana) | A huella | — | acceso inmediato PDF · plantillas editables · guía paso a paso · te lo envío WhatsApp PDF · planner imprimible · hotmart ebook (+12 huellas por subagente y 16 conteos por page_id) | 2 tarjetas (Nutri Listo 14/50; Garage Clásico AR 10/27); 6 señales | nodos nuevos: salud/materiales-nutricionistas y mecanica-automotriz/guias-autos-clasicos: superficial |
| 2026-12-09 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora contabilidad MX/CL/ES) | contabilidad/kit-contable-guatemala | SAT declaración plantillas (MX) · SII contabilidad PDF (CL) · autónomos modelos Hacienda (ES) · 7 cuadernillos plantillas Excel (+1 conteo por page_id) | 1 tarjeta (Andrea MX, 10/20); 3 señales | contabilidad/kit-contable-guatemala: superficial (MX perforado; CL sin cohorte; ES pendiente) |
| 2026-12-09 | ES (nube, mañana) | C operadores (tabla vacía: se siguen las re-mediciones de las señales del 12-07/12-08) | mecanica-automotriz + contabilidad (operadores) | 9 conteos por page_id (Manual Electricista, El Mecánico, TodoAprende ×3, Reforma tributaria, Skills Illustrated, Kits Útiles) | 1 tarjeta (TodoAprende MX, ≈49/49); 5 señales | fichas-tecnicas/manuales-visuales-todoaprende: virgen (nodo nuevo) |
| 2026-12-08 | ES (nube, tarde) | B perforar (ningún nodo libre >7 días: se perfora contabilidad/kit-contable-guatemala con fiscos nuevos) | contabilidad/kit-contable-guatemala | contabilidad PDF · casos contables · nómina plantilla · DIAN declaración (CO) · SUNAT plantillas (PE) · monotributo guía (AR) (+8 conteos por page_id) | 1 tarjeta (Formación Práctica AR, ≥47/≥50); 5 señales | contabilidad/kit-contable-guatemala: superficial (AR perforado; CO, PE sin cohorte; MX/CL pendientes) |
| 2026-12-08 | ES (nube, mañana) | B perforar | mecanica-automotriz/fichas-diagnostico | códigos OBD2 · mecánico diésel PDF · transmisión automática manual · diagramas eléctricos automotriz · manual taller motos · sensores automotriz fallas (+12 conteos por page_id) | 1 tarjeta (Kit Contable GT, Ebookify, 28/33 GT; fuera del nodo); 6 señales | mecanica-automotriz/fichas-diagnostico: profundo en ES (6 subejes mirados, ninguno ≥10 salvo OBD2 ya tarjeta) |
| 2026-12-07 | ES (nube, prueba manual) | A huella | — | hotmart · acceso inmediato PDF · plantillas editables (+9 conteos por page_id) | 1 tarjeta (Diagnóstico Certo MX, ≥11/138); 5 señales | nodo nuevo mecanica-automotriz/fichas-diagnostico: superficial |
| | | | | | | |
