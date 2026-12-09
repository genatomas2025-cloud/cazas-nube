# Caza automática — ES · C operadores · seguimiento de re-mediciones — 2026-12-09

Tabla «Operadores a seguir» y agenda de re-caza vacías: se siguieron las páginas marcadas «re-medir» en las señales del 12-07 y 12-08. Corrida de la mañana (miércoles). Hora de medición: 2026-12-09 ~06:10 La Paz (epoch 1796811005). Corte de cohorte: ad creado antes de 1796206205 (hace 7+ días). Todos los conteos con `countries: [MX,CO,AR,PE,CL,BO,EC,GT,ES]`, `ACTIVE`, `limit 50` (piso).

## Shortlist

### TodoAprende - Guias y Manuales practicos (page 1393907173802691, MX) — PASA LA VARA
- Con `page_ids` solo (50 más recientes): 15 / 50 en cohorte 7+ (total estimado 181); los 35 restantes son de hace ~6 días (tanda del 12-03, madurará a 7+ mañana).
- Con `page_ids` + `search_terms: manual visual` (ver la cola): **50 / 50 con 7+ días, todos creados hace 11 a 18 días**, total estimado 117 en el bloque. Solo MX (`countries: [MX]`): estimado 49 activos con «manual visual», es decir cohorte ≈ 49 / 49.
- Fechas de creación distintas (aprox.): 2026-11-21, 2026-11-25, 2026-11-27 (+ tanda del 12-03 y la del 12-03 con «guía práctica»). Cumple ≥ 3 fechas y ≥ 1 ad en los últimos 30 días (zombi: no).
- Molde: «<tema técnico/sanitario>: manual visual» / «<tema>: guía práctica». Temas vistos: quimioterapia y oncología, medicina de urgencias, mecánica de motos, radiografía de tórax, análisis de aguas, subestaciones eléctricas, gestión de proyectos, lean construction, ecografía ginecológica y Doppler, tableros eléctricos, motores eléctricos y variadores, pruebas metalúrgicas. Muchos ads sin título (creativo de imagen/video).
- Por tema, ningún SKU llega solo a 10 con 7+ días (urgencias ~7, radiografía ~7, motos ~7, quimio 3, aguas 3); la vara es por page_id y se cumple por la página. Fábrica multi-SKU.
- Marca personal: no (página «Guias y Manuales practicos», sin persona en nombre ni títulos). Nicho excluido: no.
- Embudo: sin URL en la API → no verificado desde la nube.
- Moneda MXN. País inferido por moneda y por el conteo `countries:[MX]`.

## Re-mediciones (señales)
| Página | page_id | Cohorte 7+/activos | Qué pasó |
|---|---|---|---|
| Manual del Electricista España/Residencial | 1523299904190973 | 0 / 50 (est. 61) | el ad más viejo tiene ~5,5 días (12-03); tandas del 12-03, 12-07 y 12-09; cambió de nombre a «Edición España»; madura desde el 12-10 |
| El Mecánico Automotriz | 1069508576236874 | 0 / 50 (est. 94) | todos creados el 12-06/07 (~2,5 días); molde «manuales y diagramas, sin cuota mensual»; re-medir 12-15 |
| Reforma tributaria | 1394329377105320 | 0 / 50 (est. 77) | el más viejo ~6,7 días; tandas diarias; temas nuevos: nómina 2027, plantilla 42 horas, multas ARCA −50 % hasta 18/12, RESICO 2027; re-medir 12-15 |
| Skills Illustrated | 1492143260638583 | 5 / 35 | solo 5 ads «Olivar ilustrado» (hace ~14 días); el resto de hace 2-3 días (AMPA, club, patronato, administrador de S.L.); no llega |
| Kits Útiles | 1359780777220772 | 6 / 12 | igual que el 12-07: 6 ads de hace ~20 días + 6 de hace 2,5 días; no llega |

No re-medidos por tiempo/orden: Diagnóstico Certo (ya tarjeta 12-07), Ebookify GT, Formación Práctica AR, Aprende con Guias Profesionales, Mapa Contable.

## Veredicto provisorio
TodoAprende: ENTRAR condicionado a verificar el embudo → destino mercado hispano con landing y precio mayor, u otro que elija el dueño. Observar qué SKU se repite (urgencias / radiografía / motos).

## Cobertura
| Consulta | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| page_ids 1523299904190973 | bloque ES | est. 61 | — | 0/50 cohorte |
| page_ids 1069508576236874 | bloque ES | est. 94 | — | 0/50 |
| page_ids 1393907173802691 | bloque ES | est. 181 | — | 15/50 |
| page_ids 1393907173802691 + «manual visual» | bloque ES | est. 117 | — | 50/50 |
| page_ids 1393907173802691 + «manual visual» | MX | est. 49 | — | cohorte ≈ 49 |
| page_ids 1393907173802691 + «guía» | MX | est. 23 | — | tanda del 12-03 (aún <7 días) |
| page_ids 1394329377105320 | bloque ES | est. 77 | — | 0/50 |
| page_ids 1492143260638583 | bloque ES | est. 35 | — | 5/35 |
| page_ids 1359780777220772 | bloque ES | est. 12 | — | 6/12 |

Trampas nuevas: `page_ids` sin keyword en una fábrica grande devuelve solo los 50 más nuevos y subcuenta la cohorte (TodoAprende: 15/50 contra 50/50 con «manual visual»); medir fábricas con `page_ids` + la frase del título.
Nodos nuevos propuestos para la cola: `fichas-tecnicas/manuales-visuales-todoaprende` (virgen).

## Lo que no se pudo verificar
Embudo, precio y tipo de entrega (API sin URL ni copy); país por ad (inferido por moneda MXN y por el conteo con `countries:[MX]`); snapshots no abiertos desde la nube.
