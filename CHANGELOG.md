# WorkshopPiHealth -- historial de versiones

## 2.10.2 -- 2026-11-28

- fix: buttons, chips and tabs no longer show a framed shadow around them (the invisible touch area was drawing Vuetify's raise shadow)

## 2.10.1 -- 2026-11-24

- Previous design with the new style: the cards, their order, columns, summary, database table and log filters are as in 2.9.2; the five-card redesign of 2.10.0 is not carried over
- Dates in words ("today 09:23", "yesterday 18:05", "23-nov 22:47") and "Now" in sentence case instead of NOW
- Kept from the new style: states as a dot and a word (no filled colored chips, "no data" a chip of outline), outlined ping chips, "See detail" 32 px, log Refresh as the main button (36) with dense fields, switches and buttons sized by the family scale (touch 40), one help fold per card

## 2.9.2 -- 2026-11-23

- optional files are never requested when absent

## 2.9.1 -- 2026-11-22

- select arrows, one focus ring per field, shared family stylesheet split

## 2.9.0 -- 2026-11-22

- One common page bar and 44 px fields

## 2.8.3 -- 2026-11-22

- Rebuild with shared update: start-up card split into modules, neutral Spanish texts, service texts resynced, unused .wf-index rule dropped

## 2.8.2 -- 2026-11-22

- Tuteo in texts (no voseo in es.json).

## 2.8.1 -- 2026-11-22

- Visual review round: single hover and focus for inputs and controls (family styles), 44 px switch and checkbox rows, range picker field 44 px.

## 2.8.0 -- 2026-11-22

- Style unification: shared write state with result, zone and sheet in the journal card and alert actions, compact header and role tag, alert switches 44 px, chart text 12 px, stacked cells in tables on narrow windows, help popovers become the family fold.

## 2.7.0 -- 2026-11-21

- New "Programs" card: CPU (in percent of one core, so 200 % is two cores busy) and memory of the Duet control, web and plugin servers and of the workshop service itself, with help. The numbers come from the service (`healthPi.processes`, service 2.59.0); with an older service the card does not appear. A program using one whole core or more shows in orange. The G-code bridge is measured too. The plugin service's CPU includes the plugins it runs.
- The System log card (administrator only) now also reads the workshop's own logs: the service log and the runs of the start-up (what each run changed), with the same period, level, search and follow-live controls as the journal. A service log that is off says so instead of showing an empty list.
- System log card: fits a 390 px screen (the title, the switches and the Refresh button wrap, and the four filters stack instead of pushing the page wider), with the family colour tokens and nothing under 12 px.
- System log card: a short closed list of known harmless lines (the Wi-Fi driver's "Unknown Frame", the .NET warning about Wi-Fi 7 and the AppArmor profiles loaded at boot) is hidden by default, so they no longer look like red alarms; the switch "Show known noise" shows them dimmed and tagged, and the card says how many are hidden. AppArmor DENIED lines and every other error stay as they are.
- Needs WorkshopService 2.59.2 or newer.

## 2.6.0 -- 2026-11-21

- System log card: reads the journal of one unit through the service (journal.read, administrator only), with window, level, search and follow live

## 2.5.11 -- 2026-11-20

- Own calendar in the date range picker (no native date/time fields); PiHealth: the stored-data table moves to the service

## 2.5.10 -- 2026-11-18

- accessRev: the page asks whoami at once when the service says the access changed

## 2.5.9 -- 2026-11-18

- Access changes (users or roles switched off or on, a role changed) reach the page: it asks whoami again while in view

## 2.5.8 -- 2026-11-18

- Session sign-in buttons with their icon and a softer blink (shared notice); WorkshopPiHealth rebuilt

## 2.5.7 -- 2026-11-17

- Back to the previous look: the family design pieces of the last rounds are removed (steppers, docks, big readings, token fills)

## 2.5.6 -- 2026-11-13

- Phase 6: family design pieces (docks, step numbers, fills and dark palette as shared tokens)

## 2.5.5 -- 2026-11-13

- Phase 6: family design pieces (docks, step numbers, fills and dark palette as shared tokens)

## 2.5.4 -- 2026-11-13

- Access notices name what they lock (JS and Vue), locked covers say which section they cover

## 2.5.3 -- 2026-11-12

- Session reconcile, access notices name what they lock, kiosk native number keyboard

## 2.5.2 -- 2026-11-12

- Kiosk PIN: read-only field and number pad only, no full keyboard

## 2.5.1 -- 2026-11-11

- User report 2026-11-11: shutdown without session, kiosk PIN pad, hive confirm color, wheel release and Z keys, version in every page bar

## 2.5.0 -- 2026-11-11

- Block with reason: the alert switches say why they are blocked (auth.can, one call per screen)

## 2.4.26 -- 2026-11-10

- Recipes relative to the G-code (Printing), session role switch and UI fixes (26), SD layout manifest

## 2.4.25 -- 2026-11-09

- SD layout: mode files move to sys/workshop/modes, hook macros, templates for air assist, status LEDs and CNC buttons, bar buttons with a missing macro locked, unmigrated modes notice

## 2.4.24 -- 2026-11-07

- UI fixes from the 18 screenshots: session and role locks, floating camera and Jog, Model colours, bed editor, calibration assistant

## 2.4.23 -- 2026-11-06

- Refusals: the sign-in chip and only the note nearest to the touch blink; a reason fits its text so the blink rings the words

## 2.4.22 -- 2026-11-06

- Side bar and session: the bar follows the session, the real icon with a small lock, the needed role under the name; a page follows a sign-in made in another tab

## 2.4.21 -- 2026-11-06

- Roles y permisos: una razon por grupo, rechazos nunca en rojo, controles bloqueados visibles, secciones con candado, permisos con allow/deny

## 2.4.20 -- 2026-11-06

- Macros of sys/workshop/macros are now in folders (axis, zcal, focus, work, guard, laser, probe, system); install together with the service and the SD migration

## 2.4.19 -- 2026-11-05

- Shared family.css: subsection spacing, color input, touch help geometry

## 2.4.18 -- 2026-11-05

- Session state, refusals and notices unified; errors kept as objects; 403 names the action

## 2.4.17 -- 2026-11-05

- Session notices and help standard: one voice for sign-in and role refusals, shared help tips, identity change resets what the session showed

## 2.4.16 -- 2026-11-05

- Darker primary button hover, Workbench save label, generic RS485 notes

## 2.4.15 -- 2026-11-05

- Sign out no longer reopens the PIN dialog

## 2.4.14 -- 2026-11-04

- Rebuilt with the readable text colours, the shared start-up card and the session notice

## 2.4.13 -- 2026-11-04

- ErrorNotice: no second sign-in notice (the page bar chip says it)

## 2.4.12 -- 2026-11-04

- Start-up card locked without a session; shared help tip; session chip class

## 2.4.11 -- 2026-11-03

- Session: standard login notice (shared ErrorNotice)

## 2.4.10 -- 2026-11-03

- Charts: the unit label no longer overlaps the top value of the Y axis

## 2.4.9 -- 2026-10-31

- Lot 2: one relay client, camera client folder, single gallery, one presence helper, shared resources released at the last plugin, flash for the operator

## 2.4.8 -- 2026-10-31

- Hides what names a plugin that is absent; a plugin is active only by the machine list

## 2.4.7 -- 2026-10-30

- The history takes the range picker (any stretch; needs the Service 2.21.35)

## 2.4.6 -- 2026-10-30

- The charts no longer register the zoom plugin for every chart of DWC (it threw an error once a second in the temperature chart of the dashboard)

## 2.4.5 -- 2026-10-30

- Manifest: sbcRequired true (needs WorkshopService); side bar keeps the group names

## 2.4.4 -- 2026-10-29

- Phone layout fixes (44 px touch targets, no overflow), Workbench full-screen section picker, clamps hint, interrupted jobs off the table, Machine scale label

## 2.4.3 -- 2026-10-29

- Audit and UX fixes: Jog owns workzeroaxis.g, restart notice with time, shared pulse table with update and download, side bar tooltips, spacing, wider field

## 2.4.2 -- 2026-10-29

- State chips with an icon: the icon carries the color and there is no dot (family.css); chosen chip tinted

## 2.4.1 -- 2026-10-29

- PID chart read from the service (any screen), Activity shows its active filters, health state without the duplicate icon

## 2.4.0 -- 2026-10-29

- Side bars: no gray line, a chosen item goes to the start of its section; Printing: start-up chip without the mode rows, tests notice only when the chip is not green, no-sensor fault reading; Vision: settings cards packed in columns, laser crosses only with Laser mode; Zones: visible mode dot

## 2.3.28 -- 2026-10-28

- Design family: final shared styles

## 2.3.27 -- 2026-10-28

- Design family: page bar with lead, own design css removed, section color as --wf-sec

## 2.3.26 -- 2026-10-28

- Header badge icon always white; Lights: how-it-works note inside the Summary, save bar only with changes

## 2.3.25 -- 2026-10-28

- Minimalist design: neutral page bar with a solid badge, neutral cards with a 2 px top line, state as dot and word, no colored edges

## 2.3.24 -- 2026-10-28

- Menu caption back to System health

## 2.3.23 -- 2026-10-27

- Plan warnings in words, risk dialogs in DWC style, mesh point selection, link to Machine modes

## 2.3.22 -- 2026-10-27

- Side bar no longer makes the page jump when a shorter section is chosen; start-up chip as in every page (header, same wording)

## 2.3.21 -- 2026-10-26

- Run-time guard: the 3.6 build refuses to start on a host with window.DWC and the 3.7 build outside DWC 3.7.x (visible warning); shipped as a strict per-line zip (dwcVersion 3.6 / 3.7)

## 2.3.20 -- 2026-10-26

- Shorter menu caption

## 2.3.19 -- 2026-10-24

- Start-up assistant: active lines highlighted, single-step way back, dark select options; Lights time picker and defaults; Printing FFF switch; Mesh handles above the points

## 2.3.18 -- 2026-10-24

- Start-up card reports its pending count to the service (machine setup list)

## 2.3.17 -- 2026-10-23

- Follow a sign-in or logout made in another tab

## 2.3.16 -- 2026-10-23

- One sign-in for every tab (token in localStorage)

## 2.3.15 -- 2026-10-23

- Header: no health chip while signed out

## 2.3.14 -- 2026-10-23

- Compact live job strip in the bar; page header treats an expired session as sign in; numeric PIN field

## 2.3.13 -- 2026-10-23

- Page header asks who is signed in; PIN field is numeric

## 2.3.12 -- 2026-10-23

- Common page header: health chip, session chip, quiet start-up icon when ready

## 2.3.11 -- 2026-10-22

- Side-bar pin only while the bar is open; Lights panel counts only the faults the service marks

## 2.3.10 -- 2026-10-22

- Pin on every side bar, thin scrollbars, one sign-in dialog

## 2.3.9 -- 2026-10-22

- Sign-in never opens by itself; keyboard only on touch

## 2.3.8 -- 2026-10-22

- Fix names, values and catalog markers the English rename left behind

## 2.3.7 -- 2026-10-22

- Sessions made clear: not-signed-in chip, sign-in on visitor 403, refusal toast

## 2.3.6 -- 2026-10-22

- Sign-in dialog focus and kiosk keyboard helper; Jog blocked touches explained

## 2.3.5 -- 2026-10-22

- Kiosk keyboard helper call, sign-in dialog font

## 2.3.4 -- 2026-10-22

- Jog and bars tell why an action is blocked and ask for the session; Jog loses the Machine pointer sections

## 2.3.3 -- 2026-10-22

- Sign-in dialog redesign and on-screen keyboard; single floating panel for power actions; risk bar on one line; Jog gear and scrollbar; side tabs transition

## 2.3.2 -- 2026-10-21

- PIN sign enters by itself when the PIN has the length that worked last time

## 2.3.1 -- 2026-10-21

- Page routes in English with redirects from the old ones, localStorage keys migrated to English

## 2.3.0 -- 2026-10-21

- Health history from the service with range selector, read-only for lower roles

## 2.2.3 -- 2026-10-21

- Page reloads when the DWC language changes; Vision pins dsf-python below 3.7; meter wizard copy over http

## 2.2.2 -- 2026-10-21

- English migration: texts through the catalog, no in-browser translator, interfaces per part

## 2.2.1 -- 2026-10-20

- English names: remaining values, ids, theme panels and the Vision backend keys (fixes a mismatch with the page)

## 2.2.0 -- 2026-10-20

- All the code, data keys and enum values are in English; stored data is converted by the one-off migration script

## 2.1.2 -- 2026-10-18

- Start-up entry is a chip in the page header

## 2.1.1 -- 2026-10-16

- Start-up row is only the live-job bridge (Duet services are in the table of the page and cannot be started from here)

## 2.1.0 -- 2026-10-16

- Start-up card is now a dialog opened from a strip on the page (one card per function, progress, step-by-step assistant), with a plain explanation for every row

## 2.0.9 -- 2026-10-16

- Start-up assistant (shared piece), Lights: the strip pin is chosen in Advanced (plain LED removed)

## 2.0.8 -- 2026-10-15

- Start-up card (shared piece): Printing assistant renamed so it no longer collides with the card

## 2.0.7 -- 2026-10-15

- Rebuilt with the shared start-up card piece

## 2.0.6 -- 2026-10-15

- Spanish texts with accents and enie

## 2.0.5 -- 2026-10-15

- Hide every mention of another plugin when it is absent

## 2.0.4 -- 2026-10-14

- Cleanup: no more lookups of the old service Id (PiCustomCodes) or mentions of the removed custom G-codes

## 2.0.3 -- 2026-10-14

- Header is a card row (same as the other pages) instead of a card title

## 2.0.2 -- 2026-10-13

- Files and macros written by the plugin are in English; bilingual risk texts

## 2.0.1 -- 2026-10-13

- Official localization completed: no Spanish text left in the sources, texts with parameters are single keys

## 2.0.0 -- 2026-10-13

- Needs WorkshopService 2.0: calls its central API (POST /machine/WorkshopService/api) instead of the custom codes M9003 / M9010, which are gone

## 1.7.0 -- 2026-10-13

- Official DWC localization: es.json / en.json via registerPluginLocalization

## 1.6.1 -- 2026-10-12

- Read-only database summary with link to Services; heartbeat; system wording

## 1.6.0 -- 2026-10-12

- Salud: reparar fechas danadas, estado desde DWC y solo con la pagina a la vista; dwcVersion 3.6; sin sbcRequired

## 1.5.2 -- 2026-10-11

- Declara la dependencia de WorkshopService

## 1.5.1 -- 2026-10-11

- Respaldos: aviso cuando no hay memoria USB para elegir otro lugar

## 1.5.0 -- 2026-10-11

- Carpetas en ingles bajo 0:/sys/workshop (datos, disenos, malla, cortar por partes); arreglos de la Mesa de trabajo

## 1.4.1 -- 2026-10-11

- Las paginas vuelven a cargar (punto y coma en safe-saving.js)

## 1.4.0 -- 2026-10-11

- Id nuevo en ingles (Workshop...) y guardado seguro ante cortes de luz

# TallerSalud -- historial de versiones

## 1.3.1 -- 2026-10-11

- Compatibilidad con los Id nuevos en ingles (etapa 1, sin cambiar el Id); Motores: tabla de referencias del techo de pulsos

## 1.3.0 -- 2026-10-10

- Base de datos: libre de la tarjeta, explicacion, alerta de poco espacio

## 1.2.0 -- 2026-10-10

- Tarjeta Base de datos del Servicio de la Pi (solo si existe)

## 1.1.11 -- 2026-10-10

- Con el servicio de la Pi detenido, los datos extendidos se atenuan con el aviso de que no estan al dia

## 1.1.10 -- 2026-10-10

- Estilo comun segun DESIGN.md (alto de botones, colores de la paleta, encabezados)

## 1.1.9 -- 2026-10-10

- Los comandos de la pagina van por HTTP desde el primero (antes salian por G-code mientras cargaban los plugins) y reintentan ~15 s si el servicio se esta reiniciando

## 1.1.8 -- 2026-10-10

- Estandar de advertencias y nombre visible del servicio (Servicio de la Pi)

## 1.1.7 -- 2026-10-10

- Comunicacion: el aviso de falta el servicio de la Pi explica en el lugar como se comunica la Pi con la Duet (antes enlazaba a GitHub)

## 1.1.6 -- 2026-10-10

- Aviso con enlace a la explicacion cuando falta el servicio de la Pi (sin modo SBC, sin PiCustomCodes o detenido)

## 1.1.5 -- 2026-10-10

- Linea de diseno comun: colores por significado, encabezado con el icono del menu, textos legibles con el tema claro de DWC

## 1.1.4 -- 2026-10-09

- Ctrl+rueda / Ctrl+tecla pasan al zoom de Chrome

## 1.1.3 -- 2026-10-09

- Fila del Puente G-code generica: cuantos programas y sus nombres, en vez de 'Cliente del puente conectado'

## 1.1.2 -- 2026-10-09

- Graficos: el tooltip se ve tambien en escala 'sin picos' (antes quedaba fuera del grafico)

## 1.1.1 -- 2026-10-09

- Pantallas agrupadas por equipo (antes salia esta Pi y la PC repetidas, una por sesion)

## 1.1.0 -- 2026-10-09

- Salud de la Pi completa: voltaje y limitacion, WiFi y conexiones, servicios, Duet, pantallas, y alertas al celular que se prenden/apagan

# TallerSalud

## 1.0.0
- Pagina "Salud de la Pi": CPU, temperatura, RAM y almacenamiento de la Raspberry Pi, con estado (OK / alerta / limite) y graficas de la ultima hora. Lee los datos que DSF ya publica en el object model (sbc, volumes): no agrega carga a la Pi.
