# Diagnóstico (solo lectura)

Comprobar disponibilidad/sintaxis de cada comando. El inventario se entrega siempre, incluso con meta alcanzada. Medir por categorías y por niveles, no limitar la cobertura por alcanzar un número. Registrar cada raíz/categoría como medida, parcial, ausente comprobada o no medida con razón; no confundir ausente con cero desconocido. No ejecutar todos los comandos de forma indiscriminada.

## Mac y espacio
```sh
uname -s
uname -m
sw_vers
df -h /System/Volumes/Data
df -k /System/Volumes/Data
tmutil listlocalsnapshots /
```
Usar bloques disponibles de 1024 bytes para GB decimales. Snapshots pueden retener espacio; macOS gestiona los locales de Time Machine. No eliminarlos.

## Medición por niveles
```sh
du -x -k -d 1 "$HOME/Downloads"
du -x -k -d 1 "$HOME/Library/Caches"
du -x -k -d 1 "$HOME/Library/Developer"
du -x -k -d 1 "$HOME/Library/Logs"
```
Repetir selectivamente en Application Support, Containers y otras raíces autorizadas. No recorrer home completo de entrada: puede tardar más de 10 min. Usar límite de ejecución (60–120 s por raíz como orientación) o un proceso propio controlado; cancelar solo ese proceso, no otros. GNU timeout no está garantizado en macOS; usar gtimeout solo si ya instalado. Capturar stdout/stderr y código. Código 1 con total presente: medición PARCIAL, contar errores y señalar faltantes. Timeout sin total: DATO FALTANTE; conservar subtotales. No sumar tamaños solapados; APFS clones, snapshots, enlaces duros y archivos dispersos impiden equiparar du con ahorro real.
Papelera: du sobre ~/.Trash puede dar Operation not permitted. No ampliar permisos. Ofrecer consulta Finder (permiso de Automatización, separado):
```applescript
tell application "Finder"
  set n to count of items of trash
  set nombres to name of every item of trash
  return {n, nombres}
end tell
```
Medir tamaño como DATO FALTANTE si no accesible. Nombres solo localmente, no mostrar datos innecesarios. No vaciar desde diagnóstico.

## Descubrir proyectos
Descubrir TODAS las raíces accesibles autorizadas: comprobar existencia de ~/Projects, ~/code, ~/Developer, ~/Documents, ~/Desktop, carpetas de trabajo recientes y otras raíces indicadas por el dueño o sesiones/proyectos conocidos. Enumerar directorios de primer nivel del home sin seguir symlinks; excluir zonas protegidas y sincronizadas hasta comprobar estado. Buscar repositorios Git (también .git archivo de worktree) en cada raíz. Deduplicar por ruta canónica/identidad y no repetir subraíces cubiertas; no detenerse con la primera coincidencia. Preguntar por raíces adicionales, incluida nube. Usar rutas absolutas existentes, ROOT es una raíz autorizada.
```sh
find "$ROOT" -xdev \( -name .git -o -name node_modules -o -name .next -o -name .venv \) -prune -print
git -C "$PROJECT" worktree list --porcelain
GIT_OPTIONAL_LOCKS=0 git -C "$PROJECT" status --porcelain=v1 --untracked-files=normal
```
En iCloud Drive (por ejemplo ~/Library/Mobile Documents/com~apple~CloudDocs), consultar metadatos del objeto exacto con `/bin/ls -ldOP "$ITEM"` (O mayúscula muestra flags; d no lista hijos; P no sigue enlace). Si aparece `dataless` en la columna de flags, tratarlo como no materializado: no entrar, leer ni medir recursivamente. La ausencia de `dataless` en el padre no demuestra que todos los hijos estén locales. Comprobar nivel por nivel antes de entrar y podar cada placeholder; evitar find/du recursivo a ciegas en árbol de nube. Apple documenta también URLResourceKey.ubiquitousItemDownloadingStatusKey para estados notDownloaded/downloaded/current; si flags o proveedor son ambiguos, marcar DATO FALTANTE y no recorrer. No instalar herramientas ni activar descarga. Limitar búsqueda a subdirectorios realmente descargados, podar directorios de nube no materializados y artefactos al encontrarlos. No recorrer placeholders, no abrir archivos remotos, no forzar descarga; si proveedor puede materializar archivos por recorrido, omitir. Para medir una dependencia local, du -x -k -s de su ruta exacta, solo si toda la ruta está confirmada local. No asumir que find -xdev -prune por sí solo evita descargas. Borrar dentro de iCloud puede sincronizar la eliminación en otros dispositivos; explicitarlo, incluso para dependencias. Verificar que sean generadas, no trabajo del usuario. Algunos find son bfs u otras implementaciones: comprobar command -v find y no depender del mensaje de error literal.

## Procesos, sesiones y tareas
```sh
ps -axo pid,ppid,comm
lsof -nP -iTCP -sTCP:LISTEN
lsof -nP -p "$PID"
launchctl list
crontab -l
```
Inspeccionar únicamente procesos relevantes y archivos de configuración autorizados. No volcar argumentos con tokens/env/logs completos. Relacionar PID -> cwd/archivos -> proyecto -> puertos. lsof +D puede ser lento y parcial, limitar a candidatos. Resolver Program/ProgramArguments de plists autorizados, scripts/wrappers transitivos y referencias de herramientas. Detectar el patrón despachador que lanza otros scripts por nombre o tabla: inspeccionar configuración y tablas locales autorizadas, resolver rutas y nombres hasta script final e imports. No ejecutar scripts ni resolver dinámicamente por ejecución. Mantener visitados para ciclos; si no se conoce toda la cadena o se alcanza límite sin resolver, conservar.

## Veredicto de uso y conciliación
Antes de clasificar, aplicar los comandos y reglas de [uso.md](uso.md) y el mapa de [inventario.md](inventario.md). No consultar bases privadas ni solicitar Acceso Total al Disco. Medir todas las apps y restos comprobados; no limitarse a Spotlight. No confundir atime con apertura humana.

## Cachés, modelos, navegador, apps
- uv cache dir; npm config get cache; brew --cache; brew cleanup -n. Sin salida de brew cleanup -n con éxito significa no hay candidatos reportados.
- Medir rutas existentes: ~/.cache/uv, ~/.npm, ~/Library/Caches/Homebrew, ~/Library/Caches/ms-playwright, ~/.cache/puppeteer, ~/Library/Caches/Cypress y sus variantes configuradas. Comprobar entorno local sin revelar valores sensibles.
- Ollama: ollama list si binario y servidor están disponibles; medir almacenamiento local autorizado (ruta por defecto ~/.ollama/models, puede cambiar). Distinguir host y contenedor. Hugging Face: medir ~/.cache/huggingface o ruta configurada. Modelo interno de navegador/VM: identificar por aplicación y documentación, no inferir recreabilidad.
- Chrome: medir selectivamente Cache, Code Cache, Service Worker/CacheStorage, File System e IndexedDB en cada perfil local autorizado (~/Library/Application Support/Google/Chrome y perfiles configurados). Solo tamaños de directorios, sin leer bases, URLs ni contenido privado. Estos tres almacenes de datos no equivalen a caché HTTP: grupo C o D, nunca candidato automático.
- Apps: du -x -k -s de bundles concretos /Applications, ~/Applications; mdls -name kMDItemLastUsedDate -raw "$APP"; salida vacía, (null) o error = DATO FALTANTE para Spotlight. Como segunda fuente independiente, ofrecer al dueño revisar Ajustes del Sistema > Tiempo en Pantalla > Actividad de apps y sitios web, si ya está activo; elegir este Mac y periodo disponible. No habilitarlo, automatizar interfaz sin permiso ni acceder a bases privadas. No hay garantía de fecha histórica exacta; ausencia de uso en un periodo no demuestra desuso total. Si faltan datos, mostrar lista con tamaños y pedir al dueño identificar las que no necesita. ls -ld "$APP" para propietario. Apps integradas en macOS y /System: conservar. Apps Apple opcionales en /Applications (iMovie, Keynote, GarageBand) pueden ser desinstalables vía Finder/App Store; verificar individualmente y no borrar bibliotecas de proyectos, contenido o datos relacionados. Actualizadores descargados: medir y verificar si hay actualización en curso.
- Inventariar además `~/.npm/_npx`, `~/Library/pnpm`, `~/.cache`, `~/.local/share`, `~/Library/Application Support` por aplicación, además de rutas configuradas. Para pnpm consultar `pnpm store path` si disponible (verificar que no inicialice/modifique nada en esa versión y contexto; si incierto, medir solo ruta conocida). No asumir que ~/.local/share o Application Support son caché. Clasificar cada subbloque, verificar versión usada, referencias y coste de recuperación; deduplicar npx/npm, pnpm/store y subcarpetas de ~/.cache con sus padres. Enlaces duros de pnpm no implican ahorro equivalente al tamaño.
- Medir `/private/var/folders` por niveles si es accesible (sin sudo), y swap si es accesible; registrar permisos/mediciones parciales. No limpiar manualmente temporales del sistema ni atribuir toda esa cifra a un reinicio. Reiniciar puede liberar recursos temporales, no garantiza una cifra.

## Docker Desktop
```sh
docker context show
docker context inspect
docker info
docker system df -v
docker ps -a
docker volume ls
docker volume inspect "$VOLUME"
docker inspect --format '{{json .Mounts}}' "$CONTAINER"
```
Antes de consultar daemon, comprobar contexto efectivo y DOCKER_HOST/DOCKER_CONTEXT sin revelar datos sensibles. Si remoto o incierto no consultar. Si apagado no iniciarlo automáticamente: ofrecer sí independiente, avisar memoria, autoarranques y posibles cambios. Inventario DATO FALTANTE. Ubicar disco en Settings > Resources > Advanced (la ruta puede variar), medir du -k "$DISK_IMAGE" y ls -klsh "$DISK_IMAGE". du mide bloques asignados, ls -lh tamaño lógico. No sumar Docker.raw y objetos internos. Para puertos, revisar docker ps y dependencias de procesos host aunque no tengan conexiones en ese instante.

## Fuentes oficiales
- Docker Desktop Mac FAQ: https://docs.docker.com/desktop/troubleshoot-and-support/faqs/macfaqs/
- uv caching: https://docs.astral.sh/uv/concepts/cache/
- iCloud: https://support.apple.com/guide/mac-help/mchl1a02d711/mac
- Chrome: https://support.google.com/chrome/answer/2392709

- Apple ls (flags, -O): https://github.com/apple-oss-distributions/file_cmds/blob/main/ls/ls.1
- Apple estados de iCloud: https://developer.apple.com/documentation/foundation/urlresourcekey/ubiquitousitemdownloadingstatuskey
- Apple Tiempo en Pantalla: https://support.apple.com/guide/mac-help/mchlf2c0c770/mac
- Apple desinstalar apps: https://support.apple.com/en-us/102610
- pnpm enlaces duros: https://pnpm.io/faq

## Restos, identidad y conflictos entre sesiones
Medir por niveles las ubicaciones de terceros en /Library indicadas en uso.md, sin sudo, sin abrir secretos y sin modificar servicios. Identificar exactamente ejecutables/helpers con ps y lsof selectivo; no buscar por subcadena. Consultar decisiones de conservar en el registro local autorizado y canales de agentes disponibles; si hay conflicto no resuelto, conservar. Para symlinks internos, contar sin seguirlos, evitando montajes y placeholders; informar DATO FALTANTE si no se puede medir. Capturar atime antes de lecturas que puedan contaminar fechas. Separar comandos de lectura y acciones. No solicitar Acceso Total al Disco.

## v1.5: diagnóstico robusto y tres familias
Aplicar uso.md; no contar preferencias y sus copias como señales independientes. Medir actividad de datos por mtime hasta tres niveles, sin leer contenido. Evitar glob sin coincidencias en zsh: preferir rutas literales comprobadas con [ -e "$PATH_EXACTA" ] y find de solo lectura con patrones entre comillas; no usar expansiones sin proteger, no cambiar opciones globales del shell. Para mostrar valores usar printf '%s\\n' "$VALOR", no echo - ni interpolación como formato. No confundir ausencia comprobada con error de shell. Confirmar código de salida por comando; no encadenar diagnóstico con mutación. Para mdfind usar igualdad de bundle ID y contrastar con raíces, no ausencia de Spotlight como prueba única. Caché Go: si Go está instalado y su configuración es local, consultar `go env GOCACHE` (no ejecutar si puede disparar descarga/selección automática de toolchain; comprobar versión y entorno primero, usar modo local si compatible); medir esa ruta exacta con du antes/después. No confundir GOCACHE con GOMODCACHE. Referencia https://pkg.go.dev/cmd/go.

## Reconciliación y atribución v1.6
Aplicar uso.md e inventario.md. Consultar historial de actualizaciones de solo lectura si se observa conglomerado de fechas; no atribuir causalidad por coincidencia. No leer bases privadas. Identificar ramas inaccesibles con nombres humanos, listar snapshots en Data separado de sistema. Spotlight sin resultados en rama inaccesible es DATO FALTANTE, no cero bytes. API Foundation de capacidad importante es estimación, no asumir diferencia exacta de purgable. Pedir captura de Almacenamiento al dueño si acepta; no conceder permisos.

## v1.7: recorridos deterministas y cobertura comprobable
- Worktrees: usar `git -C "$PROJECT" rev-parse --path-format=absolute --git-common-dir` si la versión lo permite; alternativa de lectura: resolver la salida de `git rev-parse --git-common-dir` respecto a la ubicación de invocación y verificar identidad canónica. Usar `git worktree list --porcelain` y comprobar .git de cada raíz, incluidos gitdirs externos. No seguir rutas de configuración no autorizadas ni materializar iCloud. Agrupar por git-common-dir; comprobar sesiones, procesos, tareas y estado de todos los miembros accesibles. Si el principal u otro worktree está activo, o un miembro relevante no puede verificarse, proteger la familia. No entrar en .git para proponer dependencias.
- Despachador: resolver estáticamente rutas literales, concatenaciones sencillas y variables cuyo valor está demostrado (p. ej. HERE derivado del directorio del script y f"{HERE}/script.py"). Si solo se conoce el nombre, inspeccionar como hipótesis el archivo exacto en el directorio del despachador; no aceptar coincidencias de nombre como prueba de destino. Recorrer referencias alcanzables por amplitud en orden estable (ordenar nombres por ruta normalizada, respetar referencias explícitas), registrar visitados y aristas. Presupuesto inicial configurable de hasta 400 archivos, más límites de profundidad/tiempo/tamaño; no recorrer todo el home ni leer archivos con secretos. Si quedan referencias no resueltas, ramas omitidas, errores o presupuesto agotado, informar cobertura parcial y conservar herramientas posiblemente usadas. No ejecutar ni evaluar código para resolver variables.
- Spotlight: cero resultados o error no prueban ausencia. Para apps, contrastar raíces permitidas y bundle IDs directos; para archivos grandes, recorrer metadatos con find en raíces locales autorizadas, sin enlaces, sin cruzar volumen, con tiempo limitado, excluir rutas protegidas y placeholders. Informar errores, permisos y ubicaciones omitidas; no inventar cero. Escaneo rápido puede excluir raíces que solicitan consentimiento, pero debe declararlas sin medir y ofrecer ampliación explícita, sin pedir Acceso Total al Disco.
