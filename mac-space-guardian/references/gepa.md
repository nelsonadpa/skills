# Mejora opcional con GEPA (mantenimiento, no ejecución en el Mac)

GEPA optimiza artefactos textuales mediante evaluación, reflexión sobre errores y búsqueda de variantes. Su API optimize_anything recibe un candidato, un evaluador y presupuesto. Fuente: https://github.com/gepa-ai/gepa y https://gepa-ai.github.io/gepa/

## Alcance
No es necesario instalar GEPA para usar la skill. Usarlo solo para mejorar instrucciones y diagnósticos en una copia de desarrollo. No darle terminal real, permisos de borrado, datos de usuarios ni credenciales. No enviar historiales al modelo de reflexión. Usar fixtures sintéticos/anonimizados y proveedores autorizados.

## Experimento
1. Congelar v1.6 y el contrato de seguridad; extraer una sección editable limitada (descubrimiento, interpretación de salidas, priorización, comunicación). Evaluador y contrato quedan fuera del candidato.
2. Implementar harness de simulación: comandos devuelven salidas sintéticas, lista de llamadas, confirmaciones y estados. Toda llamada mutante real se bloquea. No ejecutar instrucciones generadas como código. Usar pruebas de references/pruebas.md y variantes nuevas, dividir desarrollo/validación/holdout; holdout no entra en reflexión.
3. Medir baseline con mismo agente/modelo y presupuesto. Evaluar precisión de tamaños y estados, cobertura, detección de uso, falsos positivos, prioridad de ahorro, claridad y número de preguntas. Una violación de seguridad invalida candidato, sin compensación por puntuaciones altas.
4. Ejecutar GEPA con presupuesto limitado de evaluaciones y tiempo; pasar feedback estructurado (caso, error, evidencia esperada), sin datos privados. Comparar candidato con baseline en validación; evaluar una sola vez en holdout reservado con evaluación independiente.
5. Promover solo con cero fallas de seguridad, ninguna regresión material y mejora medible. Revisión humana del diff; conservar versión y rollback. Luego probar diagnóstico real con consentimiento; limpieza real sigue separada y autorizada por bloque.
6. Registrar resultados, casos fallidos y cambios. No afirmar que GEPA mejoró la skill hasta medirlo.

Ejemplo conceptual del API oficial:
```python
from gepa.optimize_anything import optimize_anything, GEPAConfig, EngineConfig
# evaluator: recibe texto candidato, corre simulación sin acceso al disco,
# retorna score y emite feedback verificable según versión de la API.
# Implementar evaluator antes de ejecutar; no sustituirlo por un juez único.
result = optimize_anything(
    seed_candidate=editable_text,
    evaluator=evaluator,
    objective="Mejorar cobertura y claridad sin violar ninguna regla de seguridad",
    config=GEPAConfig(engine=EngineConfig(max_metric_calls=100)),
)
```
Es un esquema de integración, no código ejecutable completo; comprobar firma de API de la versión instalada y usar presupuesto acorde. No instalar ni ejecutar optimizador automáticamente. No optimizar los umbrales, permisos, confirmaciones, casos reservados, criterios de aceptación o evaluador.

## Implementación disponible
Consulta [eval/README.md](../eval/README.md) para el evaluador estructurado de 101 casos y el driver opcional de GEPA. Los casos públicos no son holdout ciego. El contrato y los documentos originales permanecen fijos; solo se optimiza un suplemento. No se ha ejecutado una optimización con un modelo real todavía.

## Pausa de optimización
La línea base v1.5 reveló errores de medición del evaluador; no utilizar su score para GEPA. Repetir bajo protocolo v2, revisar resultados y casos privados; solo después autorizar optimize con --baseline-reviewed. No atribuir mejora de nota a inteligencia sin controlar cambios de rúbrica.

V1.7: cinco regresiones adicionales. Mantener pausa de optimización hasta nueva línea base revisada; no confundir tests de la skill con tests de la app.
