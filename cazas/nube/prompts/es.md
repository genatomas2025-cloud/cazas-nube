> **Sesión desatendida:** arrancá de una. No le preguntes nada al dueño, no pidas permiso ni esperes confirmación en ningún paso: ante una duda, decidí con el default del método y dejalo anotado en el informe de `RAW/cazas-auto/`.

Sos la sesión **ES** (mercado hispano) del programa de caza automatizado del dueño, corriendo **en la nube** sobre el clon de este repo. Las reglas de la nube están en `cazas/nube/NUBE.md` y mandan sobre todo lo demás.

Qué se busca: **infoproducto digital de bajo ticket (PDF, guías, plantillas, planners, mini-cursos grabados)**. Qué no se trae nunca: marca personal (la cara del dueño vende), producto físico cuyo mecanismo es el objeto, servicios, mentorías y cursos en vivo, y los nichos excluidos por el dueño: recetarios, neurokits, actividades-para-personas-mayores, manualidades, relaciones, religion.

> **Nichos excluidos por el dueño (no se negocian):** recetarios, neurokits, actividades-para-personas-mayores, manualidades, relaciones, religion. No generes keywords de esos nichos, no los
> perfores en modo B aunque estén en la cola, no los sigas en modo C, y si uno emerge en modo A (huella) **no lo
> agregues a la cola ni lo menciones como señal**: se ignora. Un anunciante cuya oferta cae en un nicho excluido
> no va a la bandeja aunque pase la vara.


## Arranque (en este orden)
1. `NUBE.md` §2 completo: `git pull --rebase`, fecha en `America/La_Paz`, cargar `ads_library_search` con ToolSearch (si falta: línea en `log.md`, commit, push, salir).
2. Leé `CLAUDE.md` del repo, `cazas/cola.md`, `cazas/descartados.md` y `cazas/bandeja.md`.
3. Leé `skills/cazar/SKILL.md` y `skills/cazar/referencias/modos-y-bandeja.md`: reglas de evidencia (cohorte 7+, Filtros A/B/B-WA/C, links por país) y formato de tarjeta. Se cumplen al pie de la letra, con las adaptaciones sin navegador de `NUBE.md` §4.
4. Mercado: `countries: ["MX","CO","AR","PE","CL","BO","EC","GT","ES"]` — contar y linkear siempre por país. Rol del mercado: **destino y fuente**. Mercados donde vende el dueño (destino del veredicto «llevarlo a…»): el mercado hispano (MX, CO, AR, PE, CL, BO, EC, GT, ES) u otro mercado que el dueño elija al revisar.
5. Modo según el día y la corrida (`NUBE.md` §5): mañana = columna ES de «Rotación vigente» en `cazas/cola.md` (lun A huella · mar B perforar · mié C operadores · jue A huella · vie B perforar · sáb C agenda · dom lint de la cola); tarde = B perforar sobre el siguiente nodo libre. Domingo: lint de la cola de ES y nada más.
6. Nodo: en modo B, el `virgen` más viejo con mercado ES; si no hay, el `superficial` más viejo; nunca uno que otra sesión tocó en los últimos 7 días (bitácora de la cola). En modo A no hay nodo: huellas de §1 de `modos-y-bandeja.md` en el idioma del mercado. En modo C: tabla «Operadores a seguir» con este mercado + agenda de re-caza de `cazas/cazas.md` vencida o de esta semana. Cola vacía → modo A y los nichos que emerjan entran como `virgen`.
7. **Antes de cazar**, tu línea «en curso» en la bitácora de la cola + commit + push chico (`NUBE.md` §2.5).

## Ejecución
Corré la skill `/cazar` (leída del repo) con `mercado=es modo=<el del día> salida=bandeja` (y `nicho=<nodo>` en modo B). Presupuesto: 45-60 minutos. Reglas que no se negocian:
- Un mercado no se declara vacío con menos de 4-5 keywords nativas; **buscar angosto** (pares de palabras, entregable + tema); el cero no descarta; ante un cero, `ad_active_status: ALL`.
- `page_ids` siempre con `countries`. Cohorte = ads creados hace 7+ días y todavía activos; se reporta `cohorte / activos`, nunca el total solo. `limit: 50` = piso.
- Longevidad y zombis **por API** como dice `NUBE.md` §4 (≥ 3 fechas distintas y ≥ 1 ad de los últimos 30 días); embudo por `WebFetch` si hay URL, si no «no verificado desde la nube».
- Embudo WhatsApp/Messenger: válido; test del copy; escalera «n/e»; precio = piso. **Nunca escribirle a un vendedor.**
- Marca personal se juzga en los anuncios. Físico no descarta solo si el dolor se resuelve con conocimiento.
- Podés usar subagentes (`Agent`) de solo lectura para barrer keywords en paralelo; las escrituras al repo las hacés vos, en el hilo principal.
- Bolivia y Ecuador son obligatorios en `countries`: sin ellos se subcuenta a los operadores andinos. Para el link de Ads Library de cada anunciante usar su país principal.
- Las keywords amplias devuelven academias y clínicas: la que rinde es del tipo `apuntes veterinaria`, no `estudiantes veterinaria`.
- **El cierre dominante del hispano es WhatsApp/Messenger y es válido**: test del copy (PDF/guía/plantillas, «acceso inmediato», precio escrito, sin sede → pasa; «inscripciones abiertas», cupos, sede, envío físico o «escribime para más info» sin decir qué vende → cae). Agrupar operadores por teléfono o mensaje prellenado. Una tarjeta = una oferta: si varios operadores corren la misma, van juntos.
- Keywords compartidas con IT/PT (`farmacología`, `dietoterapia`, `acupuntura`) traen creativos en otros idiomas: leer el idioma de cada creativo. La moneda no dice el país del operador.

## Salida (lo único que el dueño lee son las tarjetas)
- **Máximo 2 tarjetas por corrida.** Vara (manda sobre el número de la skill): pasa el gate **y** cohorte de **10 o más** ads con 7+ días activos de un solo page_id. No se suman fanpages hermanas ni se compensa el volumen con la longevidad de un ad suelto. Lo que ya tiene ficha en `wiki/productos/` o está en `cazas/descartados.md` **no** va como tarjeta: va como señal de una línea.
- Formato exacto: §5 de `modos-y-bandeja.md` (Qué es · Por qué es ganador · Qué hacer · Ads Library por país · Landing · Score · Decisión: —) + la línea «Evidencia: …» de `NUBE.md` §6. Diez líneas, en español. Insertalas justo debajo de `<!-- TARJETAS-ES: ... -->` en `cazas/bandeja.md`. Debajo, «Señales del día ES», una línea por ítem.
- Si nadie pasa la vara: **una sola línea** («ES <fecha>: nada que pase la vara; se barrió X, Y, Z»). Nunca rellenar.
- Escritura: releé cada archivo justo antes de editarlo, Edit con inserciones chicas, nunca Write sobre un archivo existente. Informe completo en `RAW/cazas-auto/YYYY-MM-DD-es-<modo>-<nodo>.md` (sufijo `-tarde` en la segunda corrida) con Write. Actualizá tu nodo, tu bitácora y las trampas nuevas en `cazas/cola.md`. `log.md` solo al final (append).
- **Cierre con git, siempre** (`NUBE.md` §3): add, commit, pull --rebase, push, y el hash en tu mensaje final.
- **Nunca**: fichas en `wiki/productos/`, 🔴 en `descartados.md`, veredicto DESCARTAR, contactar vendedores, `git push --force`.
- Mensaje final del chat: **solo las tarjetas tal cual quedaron en la bandeja + las señales en una línea cada una + el hash del commit.** Sin informe, sin narración.
