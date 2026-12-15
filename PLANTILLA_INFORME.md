# Informe de Auditoría de Seguridad — TechNova Store

- **Auditor/a:** _[tu nombre]_
- **Fecha:** _[fecha]_
- **Alcance:** `http://localhost:8080` (aplicación web, panel de administración y API REST)
- **Tipo de prueba:** Caja negra
- **Duración:** _[horas invertidas]_

---

## 1. Resumen ejecutivo

_Breve descripción, en lenguaje no técnico, del estado de seguridad de la aplicación. Debe poder
entenderlo una persona de negocio. Menciona el riesgo global, cuántos hallazgos por severidad se
encontraron y las 2-3 conclusiones más importantes (por ejemplo, si es posible tomar control del
servidor o acceder a datos de todos los clientes)._

| Severidad | Cantidad |
|-----------|----------|
| Crítica   |          |
| Alta      |          |
| Media     |          |
| Baja      |          |
| Informativa |        |

## 2. Tabla resumen de hallazgos

| ID   | Hallazgo | Severidad | CVSS 3.1 | Componente afectado |
|------|----------|-----------|----------|---------------------|
| H-01 |          |           |          |                     |
| H-02 |          |           |          |                     |
| H-03 |          |           |          |                     |
| ...  |          |           |          |                     |

## 3. Cadena de ataque (si aplica)

_Si lograste encadenar varias vulnerabilidades para conseguir un impacto mayor (por ejemplo,
de una fuga de información hasta la ejecución de comandos en el servidor), descríbelo aquí como una
narrativa paso a paso. Es uno de los puntos más valorados._

---

## 4. Detalle de hallazgos

> Repite esta ficha por cada hallazgo.

### H-0X — _[Título del hallazgo]_

- **Severidad:** _Crítica / Alta / Media / Baja / Informativa_
- **CVSS 3.1:** _puntaje_ — `CVSS:3.1/AV:?/AC:?/PR:?/UI:?/S:?/C:?/I:?/A:?`
- **Componente / endpoint afectado:** _URL, parámetro o función_
- **Categoría OWASP / CWE (opcional):** _ej. A03:2021 Injection / CWE-89_

**Descripción**

_Qué es la vulnerabilidad y por qué ocurre._

**Pasos de reproducción**

1. _Paso 1_
2. _Paso 2_
3. _..._

```
# Comandos / requests exactos usados
```

**Evidencia**

_Capturas de pantalla, respuestas del servidor, datos obtenidos (redactados si contienen
información sensible)._

**Impacto**

_Qué consigue un atacante y qué significa para el negocio._

**Remediación**

_Recomendación concreta para corregir el problema._

---

## 5. Conclusiones y recomendaciones generales

_Recomendaciones transversales (gestión de secretos, hardening, revisión de dependencias, etc.)._
