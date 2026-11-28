# Changelog de la documentación

> Registro de qué existe y en qué estado. Actualizar en cada cambio.

## 2026-11-25: nuevo diseño de los diplomas, una sola plantilla (ARK-309)
- Los diplomas de jurado, equipo (participación y podio 1.º, 2.º y 3.º) y presentador externo usan el diseño aprobado por la Scrum y el profesor (arcade azul, «VI EDICIÓN» grande, «VI» en contorno, logo real de la Universidad del Norte y **dos firmas**: primero el Director de Departamento y luego el Arquitecto de Software de Arkad). Antes eran 6 plantillas distintas (dos oscuras y cuatro blancas).
- Una sola plantilla `src/certificates/assets/diploma.html`; `diploma.logic.ts` la llena (escapa lo que escriben los usuarios), `diploma-content.ts` define qué dice cada tipo y `diploma-assets.ts` incrusta las fuentes (Unbounded, Nunito y JetBrains Mono, licencia OFL) y las imágenes: el diploma ya no depende de enlaces de Azure (la firma de Daladier vencía el 31-may-2027) ni de Google Fonts. Se borran las 9 plantillas anteriores (incluidas las 3 `certificate-empty*` sin uso).
- «VI EDICIÓN» y el «VI» grande salen del número de feria de `fair-name.ts` (`fairRomanOf`); si el periodo no es una feria, no se muestran. El tema («Uso saludable de las redes sociales») y el lema de las esquinas son de la VI edición y están en una constante (`DIPLOMA_EDITION_TEXTS`): para otra edición se cambian ahí o se dejan vacíos.
- Gotenberg: los diplomas se imprimen con `preferCssPageSize` (A4 horizontal, 1 página), `printBackground` y esperan a que el texto largo se ajuste (`waitForExpression`); `convertHtmlToPdf` acepta esas opciones y las escarapelas no cambian. Sin migración, permisos ni cambios de rutas; el front no cambia.

## 2026-11-24: «Se puede jugar en celular» como campo del videojuego (TA-36, ARK-326)
- Reemplaza la lista fija de ids del front (`mobileFriendly.ts`, arreglo rápido de ARK-317 para Brainrot Breakout).
- Migración `20261124000000_add_videogame_allow_mobile`: columna `permite_celular` (`allowMobile`, booleano, por defecto `false`) en `videojuegos` y `videojuegos_historico`. Aditiva; no marca ningún juego (el id de Brainrot Breakout cambia entre Arkad-test y producción).
- `PATCH /teams/:id` (`videogame.allowMobile`), `PATCH /videogames/:id` y `PATCH /historicals/update-historical-videogame/:id` lo cambian. Solo el Administrador: un estudiante que envía un valor distinto al guardado recibe 403 (enviar el mismo valor no es cambio). Al inscribir el equipo no se acepta.
- Lo devuelven `GET /videogames/:id`, `GET /historicals/videogames/:id/game-file`, `GET /highlighted-games` (pública), `GET /teams/:id/full` y los listados de equipos. Al archivar la edición se copia al videojuego histórico.
- [endpoints](../02-backend/endpoints.md) y [modelo de datos](../02-backend/modelo-de-datos.md) actualizados. Contrato para el front en `docs/frontend/TA-36-juegos-en-celular.md`. Al desplegar: el Administrador activa el interruptor de Brainrot Breakout en producción **antes** de que llegue el front que borra la lista fija.

## 2026-11-23: PDF de escarapelas en tabloide o carta, solo nombre y QR de 5 cm
- `GET /juror-badges/pdf` acepta `paper=TABLOID|LETTER` (opcional, por defecto `TABLOID`; otro valor → 400 «paper debe ser TABLOID o LETTER.»). Tabloide vertical (11 × 17 in): 5 columnas × 7 filas = 35 por hoja. Carta horizontal (11 × 8,5 in): 5 × 3 = 15 por hoja (en vertical solo cabrían 12). El archivo se llama `escarapelas-tabloide.pdf` o `escarapelas-carta.pdf`.
- La escarapela mide 5,4 × 6 cm en los dos tamaños: solo el nombre (7 pt, máximo 2 líneas) y el QR de 5 cm de ancho (imagen de 600 px, ≈300 ppp) con 2 mm alrededor; ya no muestra la edición ni «Jurado». Van pegadas (los cortes coinciden), centradas y con borde gris fino de corte. Antes salía en carta (Gotenberg ignoraba el `@page` A4 del HTML), 6 por hoja y QR de 3 cm.
- `CertificatesService.convertHtmlToPdf` acepta un tamaño de página opcional (`paperWidth`, `paperHeight` y márgenes para Gotenberg); los certificados no lo usan y no cambian.
- [integraciones](../02-backend/integraciones.md): nota en la fila de Gotenberg. Contrato para el front en `docs/frontend/escarapelas-tamano-de-hoja.md` (selector de tamaño). Sin migración ni permisos nuevos.

## 2026-11-20: récord global de los minijuegos de la landing (HU-52, ARK-315)
- Nuevas rutas públicas `GET /minigame-records` (top 5 de Arkadash o de una canción de Arkad Jam; sin canción, el de todas) y `POST /minigame-records` (guarda el puntaje solo si entra en el top 5), y `DELETE /minigame-records/:id` solo para el Administrador (borra un récord y devuelve el top recalculado; el `id` de cada récord solo se le entrega a él). Alias de 3 a 12 caracteres sin datos personales ni groserías (400 `MINIGAME_ALIAS_OFFENSIVE`, `minigame-alias-offensive.ts`), tope por juego (Arkadash 10 000, Arkad Jam 100 000) y límite por IP (300 consultas y 20 guardados por minuto).
- Migración `20261120215000_add_minigame_records`: tabla `record_minijuego` (solo alias, puntaje y fecha; sin datos de quien juega) con CHECK del puntaje. Se guardan solo los 5 mejores de cada pista.
- [endpoints](../02-backend/endpoints.md), [modelo de datos](../02-backend/modelo-de-datos.md), [arquitectura de módulos](../02-backend/arquitectura-modulos.md), [caché y límites](../02-backend/cache-y-throttling.md) e [inventario de rutas](../02-backend/inventario-de-rutas.md) actualizados. Contrato para el front en `docs/frontend/HU-52-records-minijuegos.md` (ARK-316).

## 2026-11-20: el push al jurado dice cuántos grupos nuevos se le asignaron y cuáles (HU-51, ARK-292)
- Al asignar grupos (manual, varios equipos a la vez, automática, suplentes, contingencia y último momento) el aviso dice «Te asignaron N grupos nuevos: códigos» y abre `/pendientes-calificar`; un solo aviso por jurado y operación. Si los códigos no caben, muestra los primeros y «y N más». Quitar o reasignar sigue con el aviso genérico «Cambios en tus equipos».
- [decisiones abiertas](../01-negocio/decisiones-abiertas.md): fila de los avisos push actualizada. Sin migración ni permisos nuevos.

## 2026-11-20: presencia solo de los jurados con equipos por calificar (BG-72, ARK-283)
- [jurados](../01-negocio/jurados.md#flujo-del-día-de-la-feria): «Presencia de los jurados» lista solo a los que llegaron y todavía tienen equipos sin calificar; vuelve a salir quien recibe un equipo nuevo.
- `GET /juror-presence`: cada fila trae `pendingTeams`; `totals` suma `withPendingTeams` y `finished` (`checkedIn` sigue contando a todos los que llegaron; los totales de indicadores cuentan solo a los listados).
- Contrato `docs/frontend/HU-23-presencia-jurado.md` actualizado. Sin migración ni permisos nuevos.

## 2026-11-20: «No podrá asistir» como ausente confirmado y grupos de cada ausente (HU-44, ARK-293)
- [jurados](../01-negocio/jurados.md#flujo-del-día-de-la-feria): «No podrá asistir» deja al jurado en «No vendrán» y Contingencia lo trata como ausente de inmediato, sin quitarle los grupos; un check-in o una respuesta informativa posterior lo devuelven a la normalidad.
- `GET /absence-alert`: cada jurado trae `groups` (`teamId`, `teamCode`, `level`, `evaluated`), `pendingGroups`, `notComing` y `notComingSince`; nueva lista `notComingJurors` (a cualquier hora) y `totals.notComing`. `missingJurors` y `totals.missing` ya no cuentan a los que no vendrán. En `GET /absence-alert/panel` el que no vendrá sale `ABSENT` también antes de la hora de control.
- `GET /juror/contingency/groups-at-risk` y `suggestions`: el que no vendrá deja de contar en los grupos que no ha calificado (`noVendra: true`, `cuenta: false`) y no se propone como suplente.
- Regla en `src/jurors/absent-juror-responses/not-coming.ts`. Sin migración ni permisos nuevos. Contrato para el front en `docs/frontend/HU-44-no-podra-asistir.md` (ARK-294).

## 2026-11-20: liberar la nota final, método y respuesta de /final-grade/me confirmados (HU-46, ARK-301)
- [evaluación y ranking](../02-backend/evaluacion-y-ranking.md#nota-final-para-los-estudiantes-hu-20): `PATCH /final-grade/release` es el método que usa el front (`PUT` responde 404). `GET /final-grade/me` documenta todos sus `status`, incluidos `NOT_GRADABLE` (HU-39) y `REJECTED` (BG-43), y que `IN_PROCESS` cubre al equipo sin nota completa (BG-48).
- Inventario de rutas en código (`route-inventory.ts`): la nota de `PATCH /final-grade/release` dice la hora de cierre del cronograma en lugar de «las 12:00» fijas.
- Prueba nueva `test/final-grade-release-http.e2e-spec.ts` (HTTP con la app completa). Sin cambios de comportamiento, migración ni permisos.

## 2026-11-20: ranking público solo con el podio y sin notas (HU-48, ARK-306)
- [evaluación y ranking](../02-backend/evaluacion-y-ranking.md): `GET /teams/final-score/by-n/:n` devuelve solo los 3 primeros de cada nivel (ya desempatados por inscripción, HU-47) con una lista blanca de campos, sin `finalScore` ni ningún otro puntaje, para todos los roles. Campos nuevos `level` y `levelPosition`; `position` = `levelPosition`. `all` trae el podio de todos los niveles. El Administrador sigue viendo todo con notas en `GET /ranking`.
- [endpoints](../02-backend/endpoints.md) e [inventario-de-rutas](../02-backend/inventario-de-rutas.md): nota en la ruta. Se edita a mano. Sin migración. El front (quitar «Todos», la lista, la nota del podio y el texto 60/40) va en ARK-307.

## 2026-11-20: desempate siempre por fecha de inscripción (HU-47, ARK-304)
- [reglas de negocio](../01-negocio/reglas-de-negocio.md#4-ranking-y-desempate): decisión del profesor del 19-nov, reemplaza P-05. Todo empate se resuelve por `fecha_registro` y, si coincide, por el id del equipo. Los profesores ya no eligen; no hay empates pendientes ni resolución manual.
- [evaluación y ranking](../02-backend/evaluacion-y-ranking.md#ranking-por-nivel-hu-04): cada empate sale con `rule: "REGISTRATION"`, `status: "RESOLVED"`, `deciders: []` y `decision: null` (campos que se conservan por compatibilidad con el front). Las decisiones guardadas antes en `decision_desempate` quedan como historial (`GET /ranking/decisions`) y no cambian el orden. `POST /ranking/finalize` ya no responde 409 y `registeredDecisions` cuenta solo las filas nuevas.
- [endpoints](../02-backend/endpoints.md) e [inventario-de-rutas](../02-backend/inventario-de-rutas.md): se quitan `GET /ranking/my-ties` y `POST /ranking/ties/decision` (ahora 404). Se editan a mano. Sin migración ni cambios de permisos. El front (quitar «Mis empates» y dejar `/tiebreaker` en solo lectura) va en ARK-305.

## 2026-11-20: desactivar el código de verificación por equipo y en toda la edición (HU-50, ARK-314)
- [endpoints](../02-backend/endpoints.md) e [inventario-de-rutas](../02-backend/inventario-de-rutas.md): `PATCH /team-verification/:teamId/required` (`ManageTeamVerificationCode`) y `GET|PATCH /settings/verification-codes` (`UpdateSettings`), solo Administrador; `GET /team-verification/status?includeLocks=true` trae además `required`.
- [modelo-de-datos](../02-backend/modelo-de-datos.md): `Team.verificationRequired` y `EventConfiguration.verificationCodesEnabled` (con quién y cuándo), por defecto `true`; acciones `CODE_DISABLED`/`CODE_ENABLED` en la bitácora. Migración `20261122000000_add_verification_code_switches`.
- [equipos-y-verificacion](../01-negocio/equipos-y-verificacion.md) y [jurados](../01-negocio/jurados.md): cuándo se pide el código; el interruptor global manda.
- Contrato `docs/frontend/HU-50-desactivar-codigo-verificacion.md` para el front (ARK-311).

## 2026-11-20: importar jurados de la edición desde Excel (HU-49, ARK-280)
- [endpoints](../02-backend/endpoints.md) e [inventario-de-rutas](../02-backend/inventario-de-rutas.md): `POST /juror-edition/import` (multipart `file`, xlsx de hasta 2 MB y 500 filas) y `GET /juror-edition/import/template`, permiso `ManageEditionJurors` (solo Administrador), solo la edición activa. Se retira `POST /juror-edition/import-previous` (ahora 404).
- [arquitectura-modulos](../02-backend/arquitectura-modulos.md): carpeta `jurors/juror-edition/import/`.
- Los correos para crear la contraseña salen en una cola con pausa (`JUROR_IMPORT_EMAIL_DELAY_MS`, en `.env.example`). Sin migración ni permiso nuevo.
- Contratos `docs/frontend/HU-25-*.md` y `HU-28-*.md`: marcado como retirado el endpoint `import-previous`.

## 2026-11-20: asignar varios equipos a un jurado (HU-42, ARK-275)
- [endpoints](../02-backend/endpoints.md) e [inventario-de-rutas](../02-backend/inventario-de-rutas.md): `POST /juror/assignments/bulk` (`jurorId`, `teamIds[]` 1 a 50, `confirmWarnings`), permiso `AssignJurors` (solo Administrador). Mismas reglas de HU-08 por equipo; un equipo bloqueado no frena a los demás (resultado por equipo `ASSIGNED` / `ASSIGNED_WITH_WARNINGS` / `BLOCKED`); advertencias juntas en un 409 `ASSIGNMENT_WARNINGS` con `blocked`; una transacción, una fila de bitácora por equipo y un solo aviso push. `POST /juror/assignments` no cambia.
- Contrato nuevo `docs/frontend/HU-42-asignar-varios-equipos.md`. Sin migración ni permiso nuevo.

## 2026-11-20: check-in obligatorio para calificar (BG-71, ARK-285)
- [evaluación y ranking](../02-backend/evaluacion-y-ranking.md) y [jurados](../01-negocio/jurados.md): `findEvaluationBlockers` agrega el bloqueo «sin check-in» (409 `JUROR_NOT_CHECKED_IN`) para el envío individual, el lote (de toda la petición) y el guardado de borradores; la lista de borradores no lo aplica. El Profesor que califica solo por su NRC (sin estar asignado) queda exento. Sin migración ni permiso nuevo.
- Contrato nuevo `docs/frontend/BG-71-check-in-para-calificar.md`.

## 2026-11-20: el seguimiento cuenta solo evaluaciones de jurado (BG-73, ARK-284)
- [evaluación y ranking](../02-backend/evaluacion-y-ranking.md) y [jurados](../01-negocio/jurados.md): «Recibidas», «Cuentan», «Faltan», la tabla por hora y la alerta de HU-12 excluyen la nota del profesor a sus NRC (filtro único `JUROR_EVALUATION_FILTER`). Sin migración ni cambio de contrato (mismos campos). Queda anotada la diferencia con la marca «Menos de 3 evaluaciones» del ranking (BG-68), que la vista cuenta con la nota del profesor.

## 2026-11-17: ver de quién es un QR antes de registrar la llegada (BG-49, ARK-251)
- [endpoints](../02-backend/endpoints.md): `GET /juror-checkin/badge?token=` (permiso `JurorCheckIn`, Staff y Administrador). Misma validación que `POST scan` (404 «Código QR no válido o de otra edición»), devuelve `juror` (id, nombre, categoría, grupos) y `checkedInAt` de la llegada activa (una anulada no cuenta) sin crear ni cambiar la asistencia. Pedido del front para ARK-252.
- [jurados](../01-negocio/jurados.md#flujo-del-día-de-la-feria): al leer un QR la mesa confirma con el nombre antes de registrar.
- [inventario-de-rutas](../02-backend/inventario-de-rutas.md): se agrega a mano la ruta nueva.
- Contrato `docs/frontend/BG-49-anular-llegada.md`: sección nueva de la vista previa del QR. Sin migración ni permiso nuevo.

## 2026-11-16: notas solo con el ranking publicado y /reports solo para el Administrador (BG-67, ARK-268)
- [evaluación y ranking](../02-backend/evaluacion-y-ranking.md): una sola regla de «notas publicadas» (`showRanking` y `showFinalGrade`). `PATCH /settings/show-ranking` responde 400 `RANKING_REQUIRES_FINAL_GRADE` sin la nota final liberada, y ocultar la nota final también oculta el ranking. Las tres rutas de notas de `/reports` pasan a ser solo del Administrador.
- [inventario-de-rutas](../02-backend/inventario-de-rutas.md): `GET /reports/videojuegoData`, `/NRCData` y `/DatosGraficoMateria` pasan de «Pública» a permiso `ExportAdminReports`; notas nuevas en `GET`/`PATCH /settings/show-ranking`. Se edita a mano; el resto sigue siendo la foto de `origin/main`.
- Contrato para el front en `docs/frontend/BG-67-notas-solo-publicadas.md` (Camilo, ARK-267). Sin migración.

## 2026-11-17: Históricos del profesor solo con sus NRC y semestre legible (BG-63, ARK-263)
- [decisiones abiertas](../01-negocio/decisiones-abiertas.md): se cierra «¿Históricos muestra solo sus NRC o todos?» con la decisión de kary del 17-nov (solo sus NRC; el Administrador, todos), que revierte la vista histórica global del 2026-10-29.
- [ediciones](../01-negocio/ediciones.md#históricos) y [equipos y verificación](../01-negocio/equipos-y-verificacion.md): `GET /professors/grading-games?includeHistorical=true` y `grading-games/filter-options` filtran los equipos y NRC históricos por los NRC del profesor (`integrante_historico_nrc.id_nrc`); los equipos sin NRC solo los ve el Administrador; `metadata.totalItems` es el total real.
- [reglas de negocio](../01-negocio/reglas-de-negocio.md): etiqueta de semestre única (`src/editions/semester-label.ts`): «2026 - 1», «2026 - Intersemestral», «2026 - 2»; en el nombre del Excel `2026-1`, `2026-intersemestral`, `2026-2`. El Excel de calificaciones marca los equipos rechazados con «(rechazado)» en la columna Equipo.
- [checklist de traspaso](../05-scrum-y-proceso/checklist-traspaso-v5.md): «histórico del profesor» ya no es una decisión abierta.

## 2026-11-17: búsqueda y origen en GET /teams (BG-53, ARK-253)
- [endpoints](../02-backend/endpoints.md): `GET /teams` acepta `search` (nombre del equipo, nombre del juego y código del equipo, sin tildes ni mayúsculas; cada palabra debe aparecer) y `origin` (`uninorte` o `externo`, mapeado a `isExternal`; otro valor responde 400). Se filtran en la consulta, con y sin `limit`, así que buscar un equipo de otra página lo encuentra y `metaData.totalItems` es el total filtrado. Sin `search` ni `origin` la respuesta no cambia. No busca por correos, integrantes ni código de verificación.
- La búsqueda reusa `src/common/utils/search-text.ts` (BG-60) en `src/teams/repositories/team-list-filter.ts`: trae solo id, nombre, código y juego de la edición, filtra en memoria y pagina en la BD por esos ids; sin `unaccent` ni migraciones. El front (debounce, volver a la página 1, «Filas: Todos») va en ARK-254.

## 2026-11-17: anular una llegada de jurado (BG-49, ARK-251)
- [endpoints](../02-backend/endpoints.md): `PATCH /juror-attendance/:attendanceId/annul` (servicio `AnnulJurorArrival`, solo Administrador) y `attendanceId` en cada fila de `GET /juror-attendance`.
- [modelo-de-datos](../02-backend/modelo-de-datos.md): columnas `anulado_en`, `anulado_por` y `motivo_anulacion` en `asistencia_jurado` (migración `20261119000000_add_juror_arrival_annulment`, solo agrega columnas e inserta el servicio).
- [jurados](../01-negocio/jurados.md#flujo-del-día-de-la-feria): quién anula una llegada y qué cambia.
- [inventario-de-rutas](../02-backend/inventario-de-rutas.md): se agrega a mano la ruta nueva; el resto sigue siendo la foto de `origin/main`.
- Contrato para el front en `docs/frontend/BG-49-anular-llegada.md` (Camilo).

## 2026-11-16: procedimiento para montar los videojuegos (TA-28, ARK-234)
- [montaje de los videojuegos](../01-negocio/montaje-de-videojuegos.md): documento nuevo para la administradora. Explica cómo se recibe el enlace, se revisa el zip (lista y cómo reconocer el motor por los archivos), se sube y se prueba «Jugar»; incluye los mensajes para los equipos, la prueba de los 6 juegos con zip en producción (los 6 abren en Chrome, Edge y Firefox) y la prueba del procedimiento en Arkad-test. Producción acepta 100 MB hasta el despliegue del 24-nov, cuando HU-40 pasa a `main` con el resto del sprint (decisión de la Scrum Master del 16-nov); los zips de más de 100 MB se suben después de esa fecha.
- [juegos web por motor](../01-negocio/juegos-web-por-motor.md): «Instrucciones para los equipos» pasa de borrador a texto para el instructivo TA-23. Cambios: entrega por enlace de OneDrive o Drive, 200 MB como máximo (ideal 50 MB o menos), solo en computador, Godot con hilos y Unity con Brotli sin fallback no soportados, y Pygame cuando esté F1.
- [equipos y verificación](../01-negocio/equipos-y-verificacion.md): el zip pasa a 200 MB (HU-40) y se enlaza el procedimiento.
- [README](../README.md): el mapa de `01-negocio` menciona los dos documentos de juegos.

## 2026-11-17: búsqueda sin tildes en check-in, Pendientes y Calificados (BG-60, ARK-260)
- `GET /juror-checkin/search`, `GET /pending-games/search` y `GET /graded-games/search` ignoran tildes y mayúsculas («oscar» encuentra a Óscar, «operacion» a «Operación Segura»). Pendientes y Calificados buscan también por código de equipo («202» o «N2-AYP-202»), además de juego, equipo, integrantes, NRC y materia (código y nombre). La forma de las respuestas, el orden y los límites (20 y 100) no cambian; `search/quick` no se toca.
- Se filtra en memoria con `src/common/utils/search-text.ts` (`normalizeSearchText`, `matchesAllWords`) y `src/pending-games/videogame-search.ts`, sin la extensión `unaccent` ni migraciones. [endpoints](../02-backend/endpoints.md) no describe los campos de búsqueda, así que no cambia.

## 2026-11-17: /nrcs sin la contraseña del profesor (BG-46, ARK-236)
- `GET /nrcs`, `GET /nrcs/:id`, `POST /nrcs` y `PATCH /nrcs/:id` devolvían el usuario `professor` completo, con `password` (hash bcrypt). Ahora traen solo `id`, `firstName`, `lastName` y `email` (constante `NRC_PROFESSOR_SELECT` en `src/nrcs/nrcs.service.ts`). El front sigue mostrando el nombre del profesor. Sin cambios de rutas, permisos ni migraciones.
- Pruebas: `nrcs.service.spec.ts` (las cuatro operaciones usan el select) y `nrcs.edition.db.spec.ts` (con un profesor con contraseña, ninguna respuesta trae `password`).

## 2026-11-16: zip de 200 MB y «Jugar» en juegos históricos (HU-40, ARK-226)
- [juegos web por motor](../01-negocio/juegos-web-por-motor.md): el back acepta zips de hasta 200 MB (antes 100 MB) y responde 413 «El archivo supera el máximo de 200 MB.». «Decisiones pendientes» pasa a «Decisiones» con lo que Allison decidió el 15 y 16-nov (200 MB, solo computador, F1–F8 en HU-40, I1 hecho, sin hilos). Sección nueva sobre los juegos de ediciones pasadas. Las instrucciones para los equipos se actualizan en TA-28 (ARK-234).
- [endpoints](../02-backend/endpoints.md): `GET /historicals/videogames/:historicalVideogameId/game-file`, pública, con la misma forma que `GET /videogames/:id` (`gameFileURL` firmada por 1 h y `entry`; vacíos si no hay zip; 404 si no existe).
- [inventario-de-rutas](../02-backend/inventario-de-rutas.md): se agrega a mano la ruta nueva y el texto de `POST /upload/zip` pasa a 200 MB; el resto sigue siendo la foto de `origin/main`.
- Contrato para el front en `docs/frontend/HU-40-jugar-juegos.md` (Camilo, ARK-225).

## 2026-11-16: juegos destacados de cualquier edición (HU-41, ARK-229)
- [endpoints](../02-backend/endpoints.md): `GET /highlighted-games?editionId=` pública (en vivo e históricos, con `play` y `hasGameFile`), `POST /editions/:editionId/highlighted-games` acepta `historicalVideogameId` (409 si ya está destacado) y `DELETE /editions/:editionId/highlighted-games/historical/:historicalVideogameId`. `GET /editions/:editionId/highlighted-games` sigue igual y solo devuelve juegos en vivo.
- [modelo-de-datos](../02-backend/modelo-de-datos.md): `juego_destacado` con `id_videojuego` opcional, `id_videojuego_historico` nuevo y el CHECK «exactamente uno» (migración `20261118000000_add_historical_highlighted_games`, solo agrega columnas y restricciones).
- [inventario-de-rutas](../02-backend/inventario-de-rutas.md): se agregan a mano las dos rutas nuevas (`PublicHighlightedGamesController` y el `DELETE historical/...`); el resto sigue siendo la foto de `origin/main`.

## 2026-11-15: contingencia con suplentes (HU-14, ARK-213)
- Contrato para el front en `docs/frontend/HU-14-contingencia-suplentes.md` (ARK-214): `GET /juror/contingency/groups-at-risk`, `GET suggestions`, `POST suggestions/accept`, `POST suggestions/reject` y `GET/PUT settings`, con ejemplos, códigos de error y qué cuenta como presente, tardío y retirado. Pide que el front envíe siempre los `substituteIds` que mostró al rechazar.
- `prisma/schema.prisma`: el modelo `SubstituteSuggestionRejection` (#292) quedó entre el comentario `///` de `FairSchedule` y su modelo; se mueve antes para que el comentario vuelva a documentar a `FairSchedule`. Solo comentarios: no cambia la base de datos.

## 2026-11-15: juegos web por motor (SP-03, ARK-38)
- [juegos web por motor](../01-negocio/juegos-web-por-motor.md): documento nuevo con la tabla de resultados por motor y navegador, R1–R6, instrucciones para los equipos (instructivo TA-23), mensajes de error de la subida, correcciones F1–F8, B1–B4, I1 y T1, y el límite de 100 MB.
- [equipos y verificación](../01-negocio/equipos-y-verificacion.md), [deuda técnica del front](../03-frontend/deuda-tecnica.md) (las cabeceras de Vite solo aplican en desarrollo) y [backlog](../05-scrum-y-proceso/backlog-y-epicas.md) enlazan el documento.
- Después del merge de #293: el documento aclara que SP-03 es un spike de investigación. Las correcciones pasan a «recomendadas» con área sugerida y estado «Por decidir», el límite de 100 MB queda como recomendación y hay una sección nueva «Decisiones pendientes (Scrum Master)». Agrega que en un iPhone real el audio no suena.

## 2026-11-15: alta del jurado de último momento (HU-24, ARK-217)
- [jurados](../01-negocio/jurados.md#jurado-de-último-momento-hu-24): sección nueva con quién lo hace, los valores fijos (Junior y Suplente), la llegada y qué pasa con el correo repetido y los nombres parecidos.
- [endpoints](../02-backend/endpoints.md): prefijo `/walk-in-jurors` (`POST /`, `GET :jurorId/team-suggestion`, `POST :jurorId/assignments`). [modelo-de-datos](../02-backend/modelo-de-datos.md): columna `jurado_edicion.alta_dia_feria`. [estructura](../02-backend/estructura-objetivo-y-convenciones.md): módulo `walk-in-juror` en `src/jurors/`.
- Botón «Asignar grupos automáticamente»: [jurados](../01-negocio/jurados.md#jurado-de-último-momento-hu-24) explica la regla (un solo nivel, el de más faltantes; tope 3; asignados antes de las 11:00 y presentes después) y [endpoints](../02-backend/endpoints.md) las rutas `team-suggestion` y `assignments`.

## 2026-11-14: pruebas e2e (TA-06, ARK-42), integración en serie (TA-24, ARK-208) y borradores con reloj desfasado
- [pruebas](../02-backend/pruebas.md): lista real de las 15 e2e y los 29 `*.db.spec.ts`, por qué corren en serie (`maxWorkers: 1`, `npm run test:db`), y estado de TA-24 y TA-06 (Hecho) y TA-11 (por hacer). Igual en la copia del front.
- [pruebas-y-verificacion](../04-devops/pruebas-y-verificacion.md): fila nueva de las e2e del front (Playwright contra Arkad-test, workflow `E2E-Arkad-test`) y el CI del back con `test:e2e` / `test:db`.
- Front: `estado-auth-y-sockets` explica que el respaldo local de un borrador se decide por versión (`baseVersion`) y no por la hora del navegador (front #310). `e2e/README.md` del front: cómo leer el resultado de una corrida y descargar el informe, con capturas.

## 2026-11-14: suplentes en lote (HU-09, ARK-215)
- [jurados](../01-negocio/jurados.md#suplentes-en-lote-hu-09): sección nueva. Se suma sin quitar grupos, se omiten los pares que ya existen, solo suplentes confirmados de la edición, reglas de HU-08 sobre todos los pares, una transacción con bitácora y un aviso de HU-22 por suplente.
- [reglas-de-negocio §5](../01-negocio/reglas-de-negocio.md#5-asignación-de-jurados): filas «Jurados por grupo» (más de 3 es válido) y «Suplentes».
- [endpoints](../02-backend/endpoints.md): `POST /juror/assignments/substitutes/bulk` (servicio `AssignJurors`, sin permisos nuevos ni migración). [arquitectura-modulos](../02-backend/arquitectura-modulos.md): subcarpeta `src/jurors/juror/substitute-assignment/`.
- Contrato para el front en `docs/frontend/HU-09-suplentes-en-lote.md` (ARK-216). [inventario-de-rutas](../02-backend/inventario-de-rutas.md) no se regenera: es la foto de `origin/main`.

## 2026-11-13: reorganización de carpetas aplicada (TA-15, ARK-51)
- Los documentos que citaban rutas o nombres viejos apuntan a la estructura nueva (`src/jurors/` en el back, `src/features/<dominio>/` en el front): [estructura-del-proyecto](../03-frontend/estructura-del-proyecto.md) (árbol reescrito), [consumo-de-api](../03-frontend/consumo-de-api.md), [arquitectura-modulos](../02-backend/arquitectura-modulos.md), [endpoints](../02-backend/endpoints.md) (`members` ya no existe), [integraciones](../02-backend/integraciones.md), [riesgos-y-deuda](../04-devops/riesgos-y-deuda.md), [inventario-de-rutas](../02-backend/inventario-de-rutas.md) (sección `PendingGamesController`) y el resto de `03-frontend/`.
- [Mapa de movimientos](mapa-de-movimientos-ark-51.md): estado «ejecutado» con los PR de cada bloque. Los diagnósticos y las convenciones no se tocan (son el «antes» y la regla).

## 2026-11-13: estructura objetivo y convenciones (TA-14, ARK-50)
- Nuevos: [estructura objetivo y convenciones del backend](../02-backend/estructura-objetivo-y-convenciones.md) (módulo por dominio, `src/jurors/`, nombres y capas), [del frontend](../03-frontend/estructura-objetivo-y-convenciones.md) (`src/features/<dominio>/`) y el [mapa de movimientos para TA-15](mapa-de-movimientos-ark-51.md). Propuesta a validar con el equipo y el profesor el 17-nov.
- Guías de contribución de back y front, [arquitectura-modulos](../02-backend/arquitectura-modulos.md), [estructura-del-proyecto](../03-frontend/estructura-del-proyecto.md), índices y [checklist de traspaso](../05-scrum-y-proceso/checklist-traspaso-v5.md) enlazan a las convenciones.
- Corregido el H4 del [diagnóstico del back](../02-backend/diagnostico-estructura.md): `members/dto/update-member.dto.ts` sigue en uso.
- Decisiones del equipo (13-nov) y ensayo local de TA-15 sin regresiones: se borra `members`; el símbolo principal se llama como su archivo (40 renombres); lo genérico queda en compartido y lo común a subdominios de `jurors` va a `features/jurors/<tipo>/`; imports entre módulos hermanos de `src/jurors/` con `src/`; regla de ubicación del front sin contradicción. El [mapa de movimientos](mapa-de-movimientos-ark-51.md) suma los archivos que entraron con #298 y #299 y corrige destinos y conteos.

## 2026-11-13: aviso al suplente al asignarle grupos (HU-22, ARK-84)
- [jurados](../01-negocio/jurados.md#aviso-al-suplente-hu-22): sección nueva con quién recibe el aviso, el correo por ACS sin datos de otras personas y qué pasa si falla.
- [endpoints](../02-backend/endpoints.md): prefijo `/substitute-notices` (`GET me`, `PATCH :id/read`, `GET unread`). [modelo-de-datos](../02-backend/modelo-de-datos.md): tablas `aviso_suplente` y `aviso_suplente_equipo`.
- Contrato para el front en `docs/frontend/HU-22-aviso-suplente.md` (consulta cada 10 s; el «Entendido» lo guarda el front). [inventario-de-rutas](../02-backend/inventario-de-rutas.md) no se regenera: es la foto de `origin/main`.

## 2026-11-13: diagnóstico de la estructura de los repos (TA-13, ARK-49)
- Nuevos: [diagnóstico del backend](../02-backend/diagnostico-estructura.md) y [diagnóstico del frontend](../03-frontend/diagnostico-estructura.md), medidos sobre `origin/dev` (`a564190`) y `origin/dev-deploy` (`10b4bd7f`), con hallazgos priorizados para TA-14 (ARK-50).
- [estructura-del-proyecto](../03-frontend/estructura-del-proyecto.md) y [deuda-tecnica](../03-frontend/deuda-tecnica.md) del front apuntan al diagnóstico para las cifras de tamaño; se corrige qué contiene `grupo 11`. Índices de [02-backend](../02-backend/README.md) y [03-frontend](../03-frontend/README.md).
- **Pendiente aparte:** las dos copias de `docs/arkad/` (back y front) difieren en 13 archivos desde antes de este cambio; reconciliarlas no es parte de TA-13.

## 2026-11-11: TA-25 (ARK-211)
- Sprint 3 pasa a 157 pts con TA-25 (cambio manual del rol de un profesor de Jurado a Profesor en producción, Santiago). Actualizados [estado-actual](../00-inicio-rapido/estado-actual.md) y [sprints-historial](../05-scrum-y-proceso/sprints-historial.md).

## 2026-11-10: hallazgos de Juan (ARK-158, ARK-188, ARK-194) y decisiones de Allison
- **Presentador externo:** puede ser persona sin equipo (HU-33) o equipo no calificable (HU-39, ARK-207). Certificado solo por correo enviado por el administrador; nadie lo descarga. Actualizados [glosario](glosario.md), [roles-y-permisos](../01-negocio/roles-y-permisos.md) y [reglas-de-negocio](../01-negocio/reglas-de-negocio.md).
- **Equipo rechazado (BG-43, ARK-205):** sin nota final ni ranking, evaluaciones conservadas. Actualizado [reglas-de-negocio](../01-negocio/reglas-de-negocio.md).
- Sprint 3 pasa a 156 pts con BG-43, BG-44 (ARK-206), HU-39 y TA-24 (ARK-208): [estado-actual](../00-inicio-rapido/estado-actual.md) y [sprints-historial](../05-scrum-y-proceso/sprints-historial.md). Claves nuevas en [backlog-y-epicas](../05-scrum-y-proceso/backlog-y-epicas.md).

## 2026-11-10: limpieza de variables, secretos y código muerto (TA-18, ARK-175)
- [riesgos-y-deuda](../04-devops/riesgos-y-deuda.md), [pipeline-y-despliegue](../04-devops/pipeline-y-despliegue.md), [runbook-incidentes](../04-devops/runbook-incidentes.md) y [checklist-traspaso-v5](../05-scrum-y-proceso/checklist-traspaso-v5.md): los `main.yml` legados de los receptores están deshabilitados (falta eliminarlos); el receptor del back es `openlabun/Arkad-Api` (antes «repo openlab»); dependencias retiradas y secretos de GitHub borrados.
- [variables-y-accesos](../04-devops/variables-y-accesos.md) e [integraciones](../02-backend/integraciones.md): secretos que quedan en `Arkad-Api` y retiro de `AZURE_BLOB_SAS_URL` del `.env` de test y prod.
- [endpoints](../02-backend/endpoints.md) y [arquitectura-modulos](../02-backend/arquitectura-modulos.md): `/teams/:teamId/members` no existe en la API (`MembersModule` no está montado).

## 2026-11-08: NRC por materia (HU-31, ARK-167)
- [equipos-y-verificacion](../01-negocio/equipos-y-verificacion.md#inscripción-registro-de-equipo): regla de un NRC por materia, de la edición del equipo, con varias materias por integrante, y los datos nuevos de `GET /nrcs/select-options`.

## 2026-11-07: qué puede editar el estudiante (BG-38, ARK-161)
- Nueva sección en [equipos-y-verificacion](../01-negocio/equipos-y-verificacion.md#qué-puede-editar-el-estudiante-bg-38) con la tabla de SP-05 aprobada por Allison; nota en `roles-y-permisos`.
- `inventario-de-rutas`: notas de `PATCH /teams/:id`, rutas de integrantes, `PATCH /students/members/:memberId/nrcs` y `PATCH /videogames/:id`.

## 2026-11-07: BG-36, notas del Excel del profesor con 2 decimales
- `reglas-de-negocio` (§7): el Excel del panel del profesor guarda las notas como números con formato `0.00` (`src/professors/excel-export.service.ts`, `gradeCellValue` y `GRADE_NUM_FMT`).

## 2026-11-07: BG-40, Excel de asignación solo con jurados de la edición
- `jurados` (Jurados por edición): `exportJurados` usa `jurorsOfEdition`; Estado y Tipo salen de la edición (`src/reports/reports.service.ts`, `getJurorAssignmentReport`).

## 2026-11-07: decisiones de la reunión con profesores (6-nov) y aclaración de externos
- **P-02 cerrada:** 60 % el promedio de los profesores que calificaron al grupo, 40 % el promedio de los jurados junior (HU-34); la nota incompleta queda en «Nota en proceso». Actualizados `glosario`, `reglas-de-negocio`, `decisiones-abiertas`, `que-es-arkad`, `evaluacion-y-ranking`, `estado-actual` y `calendario-feria`.
- **Tres tipos de participante** aclarados en `glosario`, `reglas-de-negocio` y `roles-y-permisos`: equipo normal, colegio (N0, externo, sí se califica solo con seniors) y **presentador externo** (rol nuevo HU-33: lo registra solo el administrador y nunca se califica). La nota de los colegios (promedio de seniors al 100 %) es una propuesta del 7-nov a confirmar con los profesores.
- Decididos por Allison el 7-nov: **rangos de las etiquetas de nota** (BG-32: Excelente 4.50–5.00, Muy bueno 4.00–4.49, Bueno 3.50–3.99, Aceptable 3.00–3.49, Insuficiente 0.00–2.99) y **podio propio para los equipos externos** (HU-38, ARK-204, por confirmar con el profesor). Actualizados `reglas-de-negocio`, `decisiones-abiertas`, `glosario` y `estado-actual`.
- Sprint 3 armado en Jira (142 pts, id 8): `sprints-historial`, `backlog-y-epicas` y `estado-actual`.
- Publicada la actualización en `docs/arkad/` de los repos de backend (a `dev`) y frontend (a `dev-deploy`) por PR, sin `07-`, `08-` ni `entrega-documentacion-ARK-48`. **Pendiente:** `sprints-historial` sigue sin velocidad ni retrospectiva del Sprint 2, y sus estados de Jira por ticket son del 5-nov.

## 2026-11-06: publicación en los repos (Sprint 3) y cierre de BG-14
- La carpeta se publica en `docs/arkad/` de los repos de backend y frontend (mismo contenido en ambos). **No se publican** las carpetas de accesos y credenciales ni las fuentes originales, ni la entrega original de DevOps (`entrega-documentacion-ARK-48`, que trae correos reales de pruebas); los enlaces a esos documentos se quitaron y las referencias dicen «fuera del repo».
- README del frontend reescrito (era la plantilla de Vite) y sección de documentación en el README del backend.
- **BG-14 (ARK-119):** revisada la investigación de Rafael. Causa: dato mal guardado (ya corregido en test) y zona horaria del navegador en el front. Se anota en [ediciones](../01-negocio/ediciones.md#horas-de-las-ediciones-y-zona-horaria), [deuda técnica del front](../03-frontend/deuda-tecnica.md), [backlog](../05-scrum-y-proceso/backlog-y-epicas.md), [sprints](../05-scrum-y-proceso/sprints-historial.md) y [estado actual](../00-inicio-rapido/estado-actual.md). ARK-119 pasó a «Hecho» y el arreglo del front quedó en BG-34 (ARK-157).
- Las demás pendientes de la lista de abajo siguen abiertas.

## 2026-11-05: primera versión completa de la estructura (ticket de documentación, Sprint 2)

| Área | Archivos | Estado |
|---|---|---|
| Raíz | `README.md` | completo |
| 00-inicio-rapido | `que-es-arkad`, `arquitectura-general`, `onboarding-por-rol` | completo |
| 00-inicio-rapido | `estado-actual` | parcial (foto al 5-nov; actualizar al cierre del turno) |
| 01-negocio | `reglas-de-negocio`, `jurados`, `ediciones`, `decisiones-abiertas` | completo según el backlog (P-02 abierta) |
| 01-negocio | `roles-y-permisos`, `equipos-y-verificacion` | completo (2.ª pasada: flujo de registro, verificación y permisos con el inventario) |
| 02-backend | `README`, `auth-y-sesiones`, `cache-y-throttling`, `modelo-de-datos`, `migraciones-y-seed`, `guia-de-contribucion` | completo (leído del código) |
| 02-backend | `arquitectura-modulos`, `endpoints`, `evaluacion-y-ranking`, `integraciones`, `pruebas`, `inventario-de-rutas` | completo contrastado con `origin/main` (2.ª pasada); falta el detalle de excepciones por servicio |
| 03-frontend | `rutas-y-pantallas`, `README`, `guia-de-contribucion` | completo (leído de `origin/main`) |
| 03-frontend | `estructura-del-proyecto`, `estado-auth-y-sockets`, `consumo-de-api`, `deuda-tecnica` | completo en lo verificable (2.ª pasada: sockets, `fetch` directo y pantallas grandes); no se leyó cada componente |
| 04-devops | `README`, `pipeline-y-despliegue`, `variables-y-accesos`, `runbook-promocion-a-produccion`, `riesgos-y-deuda`, `flujo-fullstack-y-ramas` | completo (según Santiago) |
| 04-devops | `runbook-incidentes`, `base-de-datos-operacion`, `docker-y-builds`, `pruebas-y-verificacion` | completo salvo el `docker run` exacto de los receptores (necesita acceso a los repos openlab) |
| 05-scrum-y-proceso | `jira-y-flujo-de-trabajo`, `roles-y-revisiones`, `calendario-feria`, `checklist-traspaso-v5` | completo / se completa al cierre |
| 05-scrum-y-proceso | `sprints-historial`, `backlog-y-epicas` | completo salvo velocidad y retrospectiva (tabla de Jira y resultados por tickets al 5-nov) |
| 06-referencia | `glosario`, `mapa-de-fuentes`, `changelog-documentacion` | completo |

**Notas de método**
- Backend leído de `repo back` en la rama local `fix/ARK-128-team-code-per-edition` (`b075066`, 59 migraciones; producción tiene 61). Frontend leído de `origin/main` (`5b70d2e`) con `git show`; la copia local del front es de mayo y no sirve.
- Se encontró y corrigió que el front **sí** tiene pruebas Vitest y que `Test-front` ya no es un placeholder.
- No se copió `NOTAS_PERSONALES_ALLISON.md`.
- Verificación: 211 enlaces relativos revisados (0 rotos) y búsqueda de IPs, llaves y contraseñas fuera de las carpetas 07 y 08 (0 hallazgos).

## 2026-11-05 (segunda pasada): pendientes resueltos
- **Jira:** tabla ticket → estado en [backlog-y-epicas](../05-scrum-y-proceso/backlog-y-epicas.md) y resultados por tickets de los sprints 1 y 2 en [sprints-historial](../05-scrum-y-proceso/sprints-historial.md). Corrige que HU-07, HU-08, HU-11 y HU-25 ya están «Hecho».
- **Backend contrastado con producción (`origin/main` `bcfe237`):** nuevo [inventario-de-rutas](../02-backend/inventario-de-rutas.md) (203 rutas, 0 sin decidir); módulos nuevos documentados en `arquitectura-modulos` y `endpoints`; `finalize` del ranking, integraciones (comportamiento ante fallos), caché y tiempos de token en sus archivos.
- **Pruebas ejecutadas:** `npm run test:ci` sobre `origin/main`: 1313 pasan, 77 omitidas, 0 fallan ([pruebas](../02-backend/pruebas.md)).
- **Frontend:** `fetch` directo (solo 2 usos), sockets (solo likes) y pantallas más grandes (`JuradosAssignment` ~1960 líneas).
- **Negocio:** flujo de registro de equipos y código de verificación; estado de permisos con el inventario. Se corrigió que el SAS de lectura dura **3 años** por defecto (no 3600 s).
- **Operación:** plan de contingencia técnico propuesto en [calendario-feria](../05-scrum-y-proceso/calendario-feria.md); cómo ejecutar los scripts de `verificacion/`.

## Pendiente para cerrar la documentación (lo que no se puede resolver sin una persona o un acceso)
1. **Comando exacto de `docker run` de los receptores:** está en repos que la cuenta `Ally2403` no puede ver (`openlabun/Arkad-Front` y el repo openlab del back). Lo completa quien tenga acceso ([docker-y-builds](../04-devops/docker-y-builds.md)).
2. **Velocidad en puntos y retrospectiva** de los sprints 1 y 2 (Scrum Master, al cerrar el 6-nov).
3. **P-02** (ponderación definitiva) y las demás decisiones abiertas con los profesores (6-nov).
4. **Fechas de vencimiento** (secreto de Entra ID, dueños de consolas) y **contacto técnico de guardia** del 26-nov.
5. Ensayar la contingencia técnica en el ensayo del 25-nov y ajustar la tabla.
6. Revisar con ojo humano las 48 rutas públicas del inventario.
7. Resultado de la feria del 26-nov y traspaso a V5; actualizar `estado-actual` al cierre del turno.
8. Detalle por servicio de lo que lanza cada excepción (no documentado servicio por servicio).
