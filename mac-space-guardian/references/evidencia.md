# Evidencia de campo y límites (reporte del usuario, 28 de noviembre de 2026)

Entorno reportado: macOS 26.3, Apple Silicon. No incluye rutas personales, nombres de aplicaciones del dueño, logs ni credenciales. No constituye una reproducción independiente de las operaciones.

## Primera sesión, anterior a la limpieza bajo v1.3
De 11 GB a 99 GB libres (88 GB de diferencia reportada), con sí por bloque. uv prune liberó 21 GiB (se usó force con procesos vivos: experiencia NO aprobada por el contrato actual); un bundle VM recreable liberó 12 GB. Se eliminaron 41 carpetas de dependencias reproducibles, excluyendo proyecto activo/worktrees con 18 procesos, cachés, modelos, imágenes, contenedores detenidos y volúmenes Docker individuales, tres anónimos sin mounts, cuatro apps, logs/actualizadores y Papelera. Para estos últimos no se conserva medida por bloque: DATO FALTANTE. Se conservaron bases activas y Playwright (dos tareas diarias). Un servidor host dependía de una base pese a cero conexiones: no usar cero conexiones como criterio suficiente. Docker.raw no devolvió espacio inmediatamente; se reportó después 34,8 GB asignados. No se usó prune global.

## Primera limpieza real bajo la skill v1.3.0
- Bloque: ocho restos confirmados de aplicaciones desinstaladas; revalidación de identidad, uso y rutas bajo HOME.
- Borrado directo denegado por control de permisos del agente; causa precisa desconocida. El usuario reportó que Finder permitió traslado de 8/8 carpetas; no extrapolar autorización ni usar Finder para eludir controles.
- Espacio antes: 102,98 GB. Tras traslado: aproximadamente 103,0 GB (sin cambio material). Tras sí separado y vaciado por Finder: 106,53 GB. Papelera reportada vacía. Delta observado: 3,55 GB; estimación previa 3,6 GB; diferencia real menos estimado: -0,05 GB. Sin incidentes reportados. No certificar ausencia de pérdida no observada.

## Hallazgos pendientes
- Restos root de terceros (plugins de audio y tarea de inicio) detectados; no eliminados.
- Falsa coincidencia de proceso por nombre parcial (Steam/MSTeams); corregida en instrucciones v1.4.
- Restos con señal de actividad de hace 94 días; posible uso web, no demostrado.
- Enlaces internos en una carpeta (150 reportados): no seguir destinos ni asumir que se eliminaron. Verificar movimiento local.
- Se reportaron 69 GB sin poder inventariar por restricciones de acceso; no atribuir todos a una causa sin medición. La aplicación futura no garantiza resolverlos: sandbox/TCC y permisos siguen aplicando. No solicitar Acceso Total al Disco para la skill.
- 36 de 49 veredictos firmes según usuario; contaminación de fechas pendiente de mejorar y validar. Registrar aperturas desde una futura app solo con consentimiento, de forma local, y sin inferir uso previo ni prometer cobertura de todos los procesos.
- No se limpiaron datos de navegador abierto (13 GB reportados), dependencias activas (19,5 GB), temporales (17 GB) ni swap (20 GB). Reinicio no probado; no prometer recuperar todas esas cifras.

## Puerta de validación antes de construir app
1. Inventario completo dentro de permisos: medir cobertura y espacio no conciliado; no declarar 100% físico si hay datos inaccesibles.
2. Veredictos: validar contaminación, falsos positivos y atribución de uso con el dueño, sin pedir permisos adicionales.
3. Limpieza: primera prueba reversible reportada completa. Repetir en v1.4 un bloque pequeño de comando propio y un bloque pequeño de dependencias reproducibles, con confirmación separada y df por fase; también repetir prueba de restos. Documentar problemas y resultados.
4. Ejecutar selftest y evaluación de agente sin herramientas reales; GEPA opcional sigue pendiente. No usar los casos públicos como holdout ciego.

La aplicación se pospone hasta validar las capacidades principales. Este documento registra lo observado y lo que falta, no afirma que v1.4 ya se ejecutó en macOS.
