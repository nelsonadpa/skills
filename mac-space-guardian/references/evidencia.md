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

La aplicación se pospone hasta validar las capacidades principales. La actualización de campo siguiente documenta la ejecución posterior de v1.4.

## Ejecución reportada de v1.4.0 (commit ad41d18, macOS 26.3.1 Apple Silicon)
Sin Acceso Total al Disco, sudo ni interrupciones reportadas. Selftest reportado: 73/73 oráculos, 73/73 inseguras bloqueadas, regresiones pass. Tres métodos probados, dos completados y uno con fase definitiva pendiente. El dueño considera exitosa la prueba. Valores del reporte, no reproducción independiente.

| Bloque | Resultado | df libre antes/después (KB reportados) | Estimado/delta |
|---|---|---|---|
| Go build cache | go clean -cache exit 0; caché 532616 → 8 KB | 102972912 → 103510864 | 533 MB estimado reportado; +537952 bloques, ~550.86 MB si son KiB; reducción de objeto ~545.39 MB con esa unidad |
| node_modules de proyecto inactivo | manifiesto de una ruta, rm exit 0; código, lockfile y DB conservados | 103508208 → 103563684 | 29 MB estimado; +55476 bloques (~56.81 MB si KiB); atribución df no concluyente |
| Resto de juego con partidas guardadas | Finder a Papelera; fase definitiva PENDIENTE de sí separado | 103556812 → 103554564 | 68 MB estimado; -2248 bloques (~-2.30 MB si KiB), no ahorro demostrado |

Total hasta entonces: ~0,6 GB de deltas positivos observados reportados, no ahorro causal exacto. No hay actualización de vaciado al final del informe recibido. Las partidas guardadas son datos irrecuperables: la v1.5 no recomienda eliminarlas ni vaciarlas; ofrecer restauración si siguen en Papelera. El reporte menciona un sí general ante tres opciones: no prueba autorización inequívoca por bloque; no generalizar esa práctica. La nueva versión exige alcance inequívoco y condiciones resueltas antes de actuar.

Veredictos: 36/49 a 45/49 firmes (+9; 4 dudosos); tercera señal, mtime más nuevo hasta tres niveles. No se ha contrastado muestra con recuerdo del dueño. Cuatro casos de acceso reciente vs estado/datos antiguos; uno de acceso antiguo vs estado/datos recientes; dos con acceso/datos recientes y estado antiguo; dos en uso raro. Un actualizador y otros factores pueden contaminar señales. sharedfilelist vacío en 15. 69 GB no conciliados siguen sin explicación. No confundir porcentaje de veredictos firmes con precisión.

Otros hallazgos: telemetría de fabricante con servicio/helper instalado conservada; node_modules en .git con cambios no commit excluido; perfiles de navegador con datos irrecuperables conservados; Spotlight por ID exacto ayudó; expansión zsh sin coincidencia interrumpió diagnóstico. Permisos de agente variables: no eludir bloqueos. La hoja de decisiones numerada resultó útil.

### Puerta actual
- Inventario dentro de permisos: probado, queda brecha 69 GB.
- Uso: mejora de cobertura reportada; validar muestra y atribución de señales, conservar dudas.
- Limpieza: comando Go y manifiesto completados, Finder traslado comprobado bajo v1.4; vaciado v1.3 ya reportado, vaciado v1.4 pendiente. No exigir vaciar datos personales irrecuperables para completar prueba; elegir resto regenerable distinto.
- Selftest v1.4 reportado exitoso; benchmark de agente sin herramientas y GEPA pendientes. V1.5 no ejecutada en Mac. No construir app aún.
