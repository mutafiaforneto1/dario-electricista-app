# ⚡ Darío Electricista — Gestión para electricistas independientes

App **web + Android** (sin cuentas, sin suscripciones) para electricistas hispanohablantes: trabajos, clientes, presupuestos, cobros, agenda y notas en un solo lugar. Los datos quedan **en tu teléfono/navegador**; nada se vende ni se comparte.

🔗 **Probar sin instalar:** https://mutafiaforneto1.github.io/dario-electricista-app/
📲 **Instalar en Android:** APK en [Releases](../../releases)

> Versión beta abierta y gratuita. Español (Argentina), pesos por defecto.

## Qué hace

- **Hoy:** resumen del día, plan hora por hora, foco Pomodoro, próximas acciones por contexto y revisión semanal guiada.
- **Agenda tipo Google** con tareas GTD (subtareas, contextos, etiquetas, proyectos, recurrencias, recordatorios insistentes con Posponer/Hecha desde la notificación).
- **Trabajos** que entran por WhatsApp (pegar, compartir o importar el chat exportado) → ficha con dirección (Maps), urgencia, estimación, cronómetro de horas, checklist y fotos. Vistas Lista / Tablero / **Proyectos de obra**.
- **Clientes** con ficha completa (teléfono, dirección, zona, conexión, estado de instalación, notas, historial, saldos) y fusión de duplicados.
- **Presupuestos** con catálogo de precios referenciales de Argentina incluido (editable; podés conectar tu propia planilla pública de Google Sheets para que se actualice sola), mano de obra desde tus horas reales, texto listo para WhatsApp y **PDF** imprimible.
- **Cobros**: pagos parciales, saldos, recibos en PDF, estadísticas mensuales y horas trabajadas valorizadas.
- **Materiales**: lista de compras + catálogo con buscador.
- **Notas estilo Obsidian** (`#etiquetas`, `[[enlaces]]`), **Mapa** de clientes con GPS, **respaldo automático** diario y export/import JSON.
- **Google Calendar + Google Tasks** (opcional): sincronización con tu cuenta desde el asistente guiado de Ajustes.
- **Personalización**: temas (claro/oscuro/auto/AMOLED/sepia), acento, fondo, tamaño de texto, ancho, esquinas y pestañas visibles.
- **Página para clientes** (`?cliente=1`): formulario público que te manda el pedido a tu WhatsApp ya ordenado.

## Instalación

### Android (recomendado)
Descargá el APK desde **Releases** e instalalo (permití “instalar desde esta fuente” si Android lo pide). Se actualiza instalando la versión nueva encima, sin perder datos.

### Web
Abrí el link de arriba en cualquier navegador. En la app instalada (APK) tenés además: notificaciones reales, Google Calendar/Tasks, recibir mensajes compartidos desde WhatsApp y widget de pantalla de inicio.

> ⚠️ Web y APK guardan datos **por separado** (navegador vs teléfono). Usá **Exportar/Importar respaldo** para pasarlos.

## Primera vez
Al abrir, un asistente te pide: nombre de tu negocio, tu WhatsApp, tu ciudad y (opcional) tu precio por hora. Todo se guarda solo en tu dispositivo y se cambia en **⚙️ Ajustes → Tu negocio**.

## Privacidad
- Tus trabajos, clientes y cobros **no salen del dispositivo** salvo que vos exportes un respaldo o conectes voluntariamente Google Calendar/Tasks o tu planilla de precios.
- Sin trackers, sin analíticas, sin cuentas. Ver [PRIVACIDAD.md](PRIVACIDAD.md).

## Desarrollo / fork
- Fuente única: `index.html` (HTML/CSS/JS sin dependencias).
- Android: WebView + puente JS (`AndroidBridge`). Compilar con el `build.sh` del proyecto (JDK + Android SDK 23 + aapt/d8/apksigner).
- Para tu propia copia pública: fork de este repo, pegá tu número/planilla en la config inyectada de `index.html` y activá Pages.

## Licencia
MIT — ver [LICENSE](LICENSE). Usala, modificala y compartila; si la mejorás, ¡mandá un PR!

---
Hecha con ⚡ en La Plata · Darío Díaz González
