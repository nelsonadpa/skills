# Veredicto de uso por bloque (solo lectura)

## Regla
El uso es obligatorio como campo de la hoja de decisiones. Medirlo antes de preguntar al dueño. Distinguir actividad de archivos, procesos y uso humano; una señal indirecta no prueba que el dueño haya abierto una app. No afirmar "la abriste hace X días" sin evidencia directa; preferir "últimas señales de actividad hace X–Y días" o "está ejecutándose ahora". Nunca llamar inútil a un archivo por antigüedad.

- EN USO: proceso actual o dependencia programada/activa comprobada (conservar aunque fechas antiguas), o dos señales independientes concordantes de actividad en los últimos 30 días.
- USO RARO: dos señales concordantes entre 31 y 180 días, sin actividad/dependencia actual.
- SIN USO: dos señales concordantes de más de 180 días, ninguna señal actual ni dependencia conocida; significa sin actividad reciente observada, no ausencia demostrada de uso humano.
- DUDOSO: señales en bandas distintas, únicas, faltantes, futuras, incoherentes, reloj incorrecto, actualización/restauración que contamina fechas, cobertura insuficiente o titularidad ambigua.
Confianza alta para proceso/dependencia comprobado o dos familias fiables concordantes con cobertura suficiente; para fechas indirectas, alta solo respecto a la banda de actividad observada, nunca certeza de apertura humana. Baja si una sola señal o discrepancia. Explicar fuentes, edades y límites. Usar fecha de referencia local, días completos, bandas 0–30, 31–180, >180. No contar dos archivos de preferencias/caché como dos fuentes independientes. En una familia usar la actividad válida más reciente y explicar excepciones.

Recomendación: EN USO -> CONSERVAR; SIN USO -> BORRAR como propuesta solo si se conoce el objeto, es desinstalable/recuperable o prescindible y no afecta datos protegidos ni dependencias; USO RARO/DUDOSO -> PREGUNTA concreta. Las reglas de protección prevalecen: si el objeto es protegido o no restaurable, CONSERVAR. Sin sí por bloque no hay borrado.

## Aplicaciones macOS
Enumerar bundles en /Applications, ~/Applications, /System/Applications y ubicaciones autorizadas; no seguir symlinks. No entrar en árboles dataless. Para cada APP local, leer exclusivamente los dos campos del Info.plist (no ejecutar el binario):
```sh
PLIST="$APP/Contents/Info.plist"
/usr/bin/defaults read "$PLIST" CFBundleIdentifier
/usr/bin/defaults read "$PLIST" CFBundleExecutable
```
Si defaults no devuelve resultado, alternativa de solo lectura: /usr/libexec/PlistBuddy -c 'Print :CFBundleIdentifier' "$PLIST" y campo CFBundleExecutable. Validar que ID y nombre son componentes simples (sin /, .., saltos de línea); no interpolar datos como comandos. Para rutas exactas existentes, confirmadas locales y sin enlaces:
```sh
/usr/bin/stat -f '%a %m %B' "$APP/Contents/MacOS/$EXE"
/usr/bin/stat -f '%m' "$HOME/Library/Preferences/$BUNDLE_ID.plist"
/usr/bin/stat -f '%m' "$HOME/Library/Containers/$BUNDLE_ID/Data/Library/Preferences/$BUNDLE_ID.plist"
/usr/bin/stat -f '%m' "$HOME/Library/Saved Application State/$BUNDLE_ID.savedState"
/usr/bin/stat -f '%m' "$HOME/Library/Caches/$BUNDLE_ID"
/usr/bin/stat -f '%m' "$HOME/Library/HTTPStorages/$BUNDLE_ID"
/usr/bin/printf '%s\n' "DATO FALTANTE"
```
%a acceso, %m modificación, %B creación (segundos Unix). Validar códigos y valores; una fecha de directorio no refleja necesariamente modificaciones de todos los hijos. Preferencias: familia de estado/configuración; savedState/caché/HTTPStorages son indicios auxiliares, no contar cada uno como prueba independiente. Ejecutable: familia de acceso binario, puede cambiar por indexación, actualizaciones, antivirus, sistema, atime diferido o deshabilitado. No leer contenidos para actualizar tiempos. Procesos: ps -axo pid,ppid,comm y lsof selectivo; confirmar identidad/ruta, no solo nombre. Inicio automático: launchctl list, plists de LaunchAgents/Daemons autorizados y tabla de despachadores; pedir al dueño consultar Ajustes > General > Ítems de inicio si falta evidencia; no conceder permisos.
Spotlight mdls puede ser vacío incluso exit 0. No depende de él. No intentar leer knowledgeC.db ni Biome; no solicitar Acceso Total al Disco. Tiempo en Pantalla solo si el dueño lo abre y comunica las estadísticas del Mac y periodo; no activarlo ni consultar bases privadas. Si faltan señales, entregar lista con datos disponibles y una pregunta concreta, no un cuestionario general.

## Otros bloques
- Proyectos: fecha último commit (git log -1 --format=%ct), cambios recientes de fuentes/configuración locales, estado Git sin escrituras opcionales, sesiones/agentes, procesos, tareas y worktrees. Commit viejo no prueba desuso. Mantener regla de 14 días, trabajo sin commit y dependencias activas. No leer código privado salvo referencia mínima autorizada para resolver dependencias.
- CLI/cachés: ruta e identidad del binario (command -v, stat), actividad de entradas de caché, procesos y callers transitivos (incluidos conectores, launchd y despachadores); no ejecutar herramienta solo para detectar uso si tiene efectos laterales. El binario puede ser compartido.
- Docker/VM/modelos: fecha de creación y, si disponible, último arranque/uso observado de contenedor o aplicación, labels/proyecto dueño, montajes, procesos y tareas. Creación no es uso; no arrancar para obtener fecha. Mantener Docker local, volúmenes y VM de usuario protegidos. No confundir fecha StartedAt de contenedor con último uso del modelo. Si apagado, indicar cobertura faltante.
- Archivos personales locales: stat %B/%a/%m y kMDItemDateAdded si existe. Fecha de creación/añadido no equivale necesariamente a descarga. Decir "añadido hace X; último acceso registrado hace Y", no "no lo abriste nunca" sin prueba. No usar atime para afirmar que el usuario ya no necesita un archivo. Quick Look solo a petición expresa, sin descargar ni enviar contenido.
- Restos de apps: cotejar identificadores de bundles instalados y helpers/servicios, ubicaciones autorizadas, procesos, launchd, apps externas y componentes compartidos. Nombre de carpeta sin coincidencia no demuestra desinstalación. Separar categoría "Restos de aplicaciones que ya borraste" solo cuando confirmada; si no, "posibles restos". Medir cada Application Support/Caches/Containers relacionado y explicar contenido probable sin abrir datos. Datos de usuario protegidos; cachés regenerables o artefactos comprobados requieren sí específico. No borrar Containers enteros.

## Fuentes
- Apple stat(2), atime/mtime: https://developer.apple.com/library/archive/documentation/System/Conceptual/ManPages_iPhoneOS/man2/stat.2.html
- Apple metadatos de acceso: https://developer.apple.com/documentation/foundation/urlresourcekey/contentaccessdatekey
- Apple Tiempo en Pantalla: https://support.apple.com/en-lamr/guide/mac-help/bv0926j3cnq2/mac
- Evidencia de campo aportada por usuario: macOS 26.3, 19 apps; Spotlight vacío; coincidencia de señales en 16/19; al menos una contradicción. No es validación universal ni prueba de aperturas humanas.

## Precisión aprendida en la primera limpieza v1.3
- Proceso: comparar ruta canónica del ejecutable observado con CFBundleExecutable/ruta de helper verificada, o bundle ID obtenido de fuente fiable. No hacer coincidencia por subcadena, ni equiparar nombres similares (Steam y MSTeams son distintos). Si no se puede resolver identidad, DUDOSO. No abrir archivos de configuración con secretos para verificarla.
- Restos de apps: un bundle ausente con modificación reciente (p. ej., 94 días) puede ser PWA, app web, extensión, servicio compartido o sincronización; mostrar señal y pregunta específica, conservar hasta aclarar. No aplicar umbral de antigüedad de manera mecánica.
- Contaminación de fechas: capturar metadatos antes de inspecciones que puedan alterar atime; no ejecutar apps para verificar. Actualización, instalación, migración, restauración, indexación y actividad del sistema pueden alterar tiempos. Comparar fecha de instalación/actualización si disponible, descartar señales contaminadas y reducir confianza. No inferir apertura humana ni declarar SIN USO si hay discrepancias. La ausencia de proceso hoy no prueba ausencia de uso histórico.
- Restos de terceros fuera del home: examinar por metadatos /Library/Audio/Plug-Ins, /Library/LaunchAgents, /Library/LaunchDaemons, /Library/PrivilegedHelperTools, /Library/Application Support; clasificar solo lectura y conservar si sin evidencia. No solicitar Acceso Total al Disco.
