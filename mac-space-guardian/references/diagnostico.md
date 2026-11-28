# Diagnóstico (solo lectura)

Comprobar disponibilidad/sintaxis de cada comando. No ejecutar todos de forma indiscriminada.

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
Preguntar raíces, revisar carpetas de trabajo conocidas y Git, incluidos worktrees. Usar rutas absolutas existentes de ejemplo, reemplazar ROOT por una raíz autorizada, no asumir ~/Developer.
```sh
find "$ROOT" -xdev \( -name .git -o -name node_modules -o -name .next -o -name .venv \) -prune -print
git -C "$PROJECT" worktree list --porcelain
GIT_OPTIONAL_LOCKS=0 git -C "$PROJECT" status --porcelain=v1 --untracked-files=normal
```
En carpetas sincronizadas: consultar estado local en Finder primero; limitar búsqueda a subdirectorios realmente descargados, podar directorios de nube no materializados y artefactos al encontrarlos. No recorrer placeholders, no abrir archivos remotos, no forzar descarga; si proveedor puede materializar archivos por recorrido, omitir. Para medir una dependencia local, du -x -k -s de su ruta exacta, solo si toda la ruta está confirmada local. No asumir que find -xdev -prune por sí solo evita descargas. Borrar dentro de iCloud puede sincronizar la eliminación en otros dispositivos; explicitarlo, incluso para dependencias. Verificar que sean generadas, no trabajo del usuario. Algunos find son bfs u otras implementaciones: comprobar command -v find y no depender del mensaje de error literal.

## Procesos, sesiones y tareas
```sh
ps -axo pid,ppid,comm
lsof -nP -iTCP -sTCP:LISTEN
lsof -nP -p "$PID"
launchctl list
crontab -l
```
Inspeccionar únicamente procesos relevantes y archivos de configuración autorizados. No volcar argumentos con tokens/env/logs completos. Relacionar PID -> cwd/archivos -> proyecto -> puertos. lsof +D puede ser lento y parcial, limitar a candidatos. Resolver Program/ProgramArguments de plists autorizados, scripts/wrappers transitivos y referencias de herramientas; no ejecutar los scripts. Si no se conoce la cadena, conservar.

## Cachés, modelos, navegador, apps
- uv cache dir; npm config get cache; brew --cache; brew cleanup -n. Sin salida de brew cleanup -n con éxito significa no hay candidatos reportados.
- Medir rutas existentes: ~/.cache/uv, ~/.npm, ~/Library/Caches/Homebrew, ~/Library/Caches/ms-playwright, ~/.cache/puppeteer, ~/Library/Caches/Cypress y sus variantes configuradas. Comprobar entorno local sin revelar valores sensibles.
- Ollama: ollama list si binario y servidor están disponibles; medir almacenamiento local autorizado (ruta por defecto ~/.ollama/models, puede cambiar). Distinguir host y contenedor. Hugging Face: medir ~/.cache/huggingface o ruta configurada. Modelo interno de navegador/VM: identificar por aplicación y documentación, no inferir recreabilidad.
- Chrome: medir selectivamente Cache, Code Cache y Service Worker/CacheStorage en perfiles locales, no sus datos privados. CacheStorage no es equivalente a caché HTTP.
- Apps: du -x -k -s de bundles concretos /Applications, ~/Applications; mdls -name kMDItemLastUsedDate -raw "$APP"; salida vacía, (null) o error = DATO FALTANTE. ls -ld "$APP" para propietario. Apps Apple/sistema: conservar. Actualizadores descargados: medir y verificar si hay actualización en curso.
- Medir temporal/swap únicamente si es accesible y necesario, sin limpiar manualmente. Reiniciar puede liberar recursos temporales, no garantiza una cifra.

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
