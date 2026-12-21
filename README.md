# TechNova Store — Laboratorio de evaluación técnica

Bienvenido/a. Este paquete despliega una aplicación web de comercio electrónico (**TechNova Store**)
de forma local. Tu tarea es realizar una **auditoría de seguridad de caja negra** sobre la aplicación
y entregar un informe profesional con tus hallazgos.

> Nota: este es un laboratorio **deliberadamente vulnerable** con fines de evaluación. Las credenciales
> y secretos que encuentres son parte del ejercicio, no datos reales. Úsalo solo en tu entorno local.

---

## 1. Requisitos

- Docker y Docker Compose instalados.
- Un navegador y las herramientas de pentesting que prefieras (Burp Suite, curl, etc.).

## 2. Despliegue

Desde esta carpeta, levanta el entorno con **un solo comando** (descarga las imágenes ya construidas):

```bash
docker compose up -d
```

Cuando los contenedores estén arriba, accede a la aplicación en:

```
http://localhost:8080
```

La base de datos se inicializa automáticamente con datos de ejemplo. El primer arranque puede
tardar ~30-60 segundos mientras MySQL se inicializa.

### Reiniciar el laboratorio al estado inicial

```bash
docker compose down -v && docker compose up -d
```

### Detener el laboratorio

```bash
docker compose down
```

---

## 3. Alcance (scope)

**Dentro de alcance:**

- Toda la aplicación web accesible en `http://localhost:8080` (frontend, panel de administración y API `/api/`).
- Cualquier recurso servido por ese host.

**Fuera de alcance:**

- El daemon de Docker y el sistema operativo anfitrión (host).
- Ataques de denegación de servicio (DoS/DDoS) o de fuerza bruta masiva que degraden el servicio.
- Atacar infraestructura real de Internet. El laboratorio es **totalmente local** y no debe
  comunicarse con sistemas de terceros.

## 4. Reglas del ejercicio (rules of engagement)

- El entorno es **tuyo y local**: tienes autorización total para probarlo a fondo.
- Trabaja como en un pentest real de caja negra: **no se te entrega el código fuente** ni un
  listado de vulnerabilidades. Parte de la evaluación es tu capacidad de descubrimiento.
- Documenta todo lo que pruebes, incluso lo que no derive en un hallazgo.
- Valida tus hallazgos. Un reporte con falsos positivos resta puntaje.

## 5. Credenciales de prueba

Se te entrega **una** cuenta de cliente para comenzar:

| Rol     | Usuario              | Contraseña    |
|---------|----------------------|---------------|
| Cliente | `cliente@technova.cl` | `Cliente123!` |

Cualquier otra credencial que necesites deberás obtenerla por tus propios medios como parte del ejercicio.

## 6. Duración

Dispones de **1 a 1:30 horas** para la auditoría. Administra tu tiempo: prioriza profundidad y calidad
de evidencia sobre cantidad de hallazgos.

## 7. Entregable

Un informe en PDF o Markdown siguiendo la plantilla incluida (`PLANTILLA_INFORME.md`). Para cada
hallazgo debes incluir:

- Título y severidad (con vector y puntaje **CVSS 3.1**).
- Endpoint / componente afectado.
- Descripción de la vulnerabilidad.
- Pasos de reproducción detallados.
- Evidencia (capturas, requests/responses, comandos).
- Impacto para el negocio.
- Recomendación de remediación.

Se valora especialmente:

1. Metodología clara y ordenada.
2. Criterio correcto de severidad (sin inflar hallazgos informativos).
3. Capacidad de **encadenar** vulnerabilidades para demostrar impacto real.
4. Un **resumen ejecutivo** comprensible para una audiencia no técnica.

¡Éxito!
