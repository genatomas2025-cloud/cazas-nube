# Caza automática — ES · C agenda · re-mediciones — 2026-12-12 (mañana)

## Shortlist
Ninguna tarjeta. Todas con `page_ids` + `countries` (9 países ES), `ACTIVE`, `limit 50`. Ahora ≈ 2026-12-12 06:10 La Paz; 7+ d = ad_delivery_start_time ≤ ~2026-12-05 06:10.

| Página | page_id | Cohorte 7+/activos | Notas |
|---|---|---|---|
| Cuentas Claras (kit autónomo 2027, ES-España) | 1471543899379249 | 1 / 22 | 16 ads creados hoy-ayer, 5 de hace ~5 d, 1 de hace 7,3 d; sigue sin cohorte; madura ~12-14 |
| Kit Nutri Pro (clon Nutri Listo) | 1539654119224796 | **9 / 33** | 9 ads creados el 2026-12-07 (hace 7,0-7,1 d) en la misma tanda; a 1 de la vara; con 5 fechas de creación; pasa 10 el 12-12/13 si no apagan. Embudo no verificado; mismo molde que la tarjeta Nutri Listo (ya en bandeja) |
| El Mecánico Automotriz | 1069508576236874 | 0 / 50 (est. 93) | muestra de los 50 más nuevos, el más viejo hace 4,0 d; tope de API; re-medir 12-15 con keyword del título |
| Mecánica sin Secretos | 1371957812677060 | **12 / 22** | 12 con 7+ d (de hace 8-18 d), 4 fechas de creación, 10 creados hace 1,3 d: operador vivo. Títulos vacíos en la API, país no devuelto (el filtro MX y el de AR/CO/PE/CL devuelven los mismos 22), moneda USD. Oferta no identificable → no pasa el gate; verificar en la PC |

No medidos hoy por no poder tener 7+ d aún (todos creados hace <4 d el 12-11): Serie Oficios (1334674903071850), Tarjetas Enfermería (1548448715008032), TIZA Planeaciones (1548331911689003). Re-medir 12-14/15.

## Veredicto provisorio
observar. Kit Nutri Pro: cohorte 9/33 (re-medir 12-13); si llega a 10 es la misma oferta de la tarjeta Nutri Listo (agrupar). Mecánica sin Secretos: posible tarjeta si en la PC se confirma qué vende.

## Cobertura
| Búsqueda | País | ACTIVE | ALL | Qué trajo |
|---|---|---|---|---|
| page_ids Cuentas Claras | 9 ES | 22 | no | 1/22 |
| page_ids Kit Nutri Pro | 9 ES | 33 | no | 9/33 |
| page_ids El Mecánico Automotriz | 9 ES | 93 (50 devueltos) | no | 0/50 |
| page_ids Mecánica sin Secretos | 9 ES; MX; AR/CO/PE/CL | 22 | no | 12/22, mismos ads en las tres |
Agenda de re-caza del hub y tabla «Operadores a seguir»: vacías.
Trampas nuevas: `page_ids` con subconjuntos de países en Mecánica sin Secretos devuelve los mismos 22: el filtro de país no separa; no sirve para saber el país.
Nodos nuevos propuestos: ninguno.

## Lo que no se pudo verificar
Copy, oferta, precio y país de Mecánica sin Secretos (API sin texto, `ad_creative_link_title` vacío); embudo de Kit Nutri Pro y Cuentas Claras; snapshots (403 desde la nube).
