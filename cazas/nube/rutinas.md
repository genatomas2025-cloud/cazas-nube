# Rutinas en la nube

| Sesión | Id de la rutina | Cron | Hora local | Hora UTC | Modelo |
|---|---|---|---|---|---|
| ES | `trig_018jJmYSgGaTDfT756How3Em` | `CRON_TZ=America/La_Paz 9 6,18 * * *` | 06:09 y 18:09 America/La_Paz | 10:09 y 22:09 | claude-sonnet-5-5 |

- Se ven y se editan en https://claude.ai/code/routines (ahí se le agrega el conector de Meta Ads a la rutina).
- Pausar / reactivar desde una sesión de Claude Code: `update_trigger` (o `RemoteTrigger update`) con `enabled: false | true` sobre cada id de esta tabla.
- Correr a mano: `fire_trigger` (o `RemoteTrigger run`) con el id.
