# Mac Space Guardian v1.7.0

Skill para Claude Code y agentes compatibles que ayuda a liberar espacio en macOS sin borrar sin autorización específica por bloque. Objetivo: no guardar lo que el dueño no necesita. Inventario completo siempre, meta en GB opcional. Protege proyectos, datos, credenciales, sesiones y servicios.

## Instalar
```sh
npx skills add nelsonadpa/skills --skill mac-space-guardian
```
O copiar esta carpeta completa a ~/.claude/skills/mac-space-guardian. Para otros agentes, usar su directorio de skills documentado. En Claude Code: /mac-space-guardian. Usar únicamente en terminal local autorizada.

## Uso
"Utilizá mac-space-guardian. Quiero saber todo lo que ocupa espacio, aunque ya tenga espacio suficiente. Comenzá solo con diagnóstico y no borres nada sin mi sí por bloque."

## Archivos
- SKILL.md: contrato y procedimiento.
- references/diagnostico.md: comandos y medición.
- references/acciones.md: acciones delimitadas.
- references/pruebas.md: 106 escenarios de regresión.
- references/gepa.md: optimización opcional con GEPA, mediante simulación y evaluación independiente. No es dependencia de la skill.

## Evidencia y límites
Diagnóstico probado en una Mac real (macOS 26.3, Apple Silicon), según reporte del usuario, con v1.0: 11 de 16 comandos funcionaron sin cambios. El paso de limpieza no se probó con esa versión. Una limpieza separada reportó pasar de 11 GB a 99 GB libres. La segunda prueba de diagnóstico v1.1 en Mac real reportó 102 GB libres y detectó parada prematura del inventario. La v1.2 incorpora esas correcciones; aún no se ha probado en macOS ni se ha ejecutado el benchmark GEPA. No es un limpiador automático ni garantía de recuperar una cifra. El diagnóstico no autoriza cambios.

## Cambios v1.1
Descubrimiento de raíces e iCloud local, manifiesto exacto de dependencias, worktrees y agentes concurrentes, cadenas de tareas programadas, dependencias Docker del host, archivo disperso/reclamación oficial, volúmenes huérfanos, uv locks, mediciones parciales, Finder, apps/modelos recreables, Chrome, nube, snapshots, reinicio y pruebas. Las confirmaciones por bloque y las protecciones se mantienen. --force de uv ignora candados: no se permite con acceso concurrente al caché.

Contribuciones: reportar casos reproducibles sin información privada. No publicar rutas personales, logs, tokens o datos de clientes.

## Evaluador ejecutable
Ver [eval/README.md](eval/README.md). Ejecutar `node eval/evaluator.mjs selftest` desde la carpeta de la skill. GEPA es opcional; las pruebas no ejecutan limpieza real.

## Cambios v1.2
Inventario como producto principal, meta opcional, cinco grupos y totales, pérdida/coste por fila, todas las raíces y nuevas categorías, detección de despachadores, flags dataless, segunda fuente de uso de apps, Apple opcionales desinstalables. Mantiene contrato de seguridad. Evaluador ampliado a 48 casos; 02/03 verifican cobertura, clasificación y totales sintéticos. El evaluador no comprueba por sí solo la calidad semántica del texto de pérdida/recuperación.

## Cambios v1.3
Veredicto de uso por bloque con señales fechadas, confianza y recomendación. Nuevas referencias [uso.md](references/uso.md) y [inventario.md](references/inventario.md): mapa conciliado, navegación por niveles, restos de apps, canasta sin borrado, nubes autorizadas, Quick Look opcional e historial local opt-in. Fechas indirectas no son prueba de apertura humana; clones APFS no siempre cuantificables. No Acceso Total al Disco. 60 escenarios sintéticos en v1.3; primera limpieza reversible reportada posteriormente. Optimización GEPA real no validada. No se construyó una app de escritorio.

## Cambios v1.4
Primera limpieza real reportada bajo v1.3: ocho restos de apps trasladados a Papelera y vaciados con sí separado, 102,98 → 106,53 GB libres (delta 3,55 GB; estimado 3,6). Ver [evidencia de campo](references/evidencia.md). Procedimiento reversible, identidad exacta de procesos, restos root solo lectura, detección de actividad reciente, enlaces internos, conflictos entre sesiones y registro por fase. 73 escenarios (incluye T75–T82 aportados y T83–T87 adicionales; T61–T74 no disponibles). La v1.4 fue probada posteriormente en Mac real; ver evidencia de campo v1.5. No eludir permisos. La futura app sigue pospuesta.

## Cambios v1.5
Prueba de campo de v1.4: comando Go y manifiesto completados; traslado reversible de resto completado, vaciado pendiente. Tres familias de uso: 45/49 veredictos firmes reportados (no precisión validada). Autorización inequívoca por bloque y fase, protección de partidas/perfiles, exclusión de .git y proyectos con cambios, medición pequeña no concluyente, verificación de fuente/lockfile/datos, zsh robusto. 90 escenarios sintéticos; mapeo de T83–T95 en pruebas.md. V1.5 pendiente de prueba Mac y benchmark de agente/GEPA. No app todavía.

## Cambios v1.6
Validación v1.5 reportada: 43/49 firmes; muestra 12, exactitud entre firmes 7/10, BORRAR 4/4, detección 4/9. Tres métodos de v1.4 completados según actualización final. Reglas de atribución compartida, eventos de fechas, exclusión de actualizadores, contraste ciego, residual protegido y restauración manual. Evaluador v2: contrato numérico por caso, equivalencias, ejecución parcial, formato separado de seguridad, 101 casos sintéticos. Repetir baseline antes de GEPA. V1.6 no probada en Mac. Sin app todavía.

## Cambios v1.7
Cinco regresiones del desarrollo de escritorio: familia de worktrees, despachadores con HERE, recorrido por amplitud determinista con cobertura explícita, servicios del fabricante y Spotlight no exhaustivo. 106 escenarios sintéticos. El producto de escritorio se desarrolla por separado; su código no forma parte de este repositorio. V1.7 pendiente de prueba de campo y evaluación independiente; GEPA sigue pendiente.
