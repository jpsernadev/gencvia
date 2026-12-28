# GENCVIA — Generador de Currículums por IA

Prompt estructurado por fases para redactar, maquetar y exportar currículums en **PDF DIN-A4** con estética editorial y fidelidad estricta a los datos del candidato. Opcionalmente, genera también una versión optimizada para ATS (PDF) y otra en Markdown. Si el entorno no permite crear el PDF, entrega un HTML listo para imprimir en A4.

## Contenido del repositorio

- `prompt_genCV_v4.md`: especificación completa del flujo de trabajo, reglas globales, tablas de paletas y criterios de verificación.
- `Plantilla_CV.jpeg`: referencia visual de cabecera con foto circular, franja de nombre y cuerpo en dos columnas.
- `README.md`: documentación general del proyecto y guía de uso.

## Flujo obligatorio (4 fases)

El sistema no debe saltar pasos ni alterar el orden:

1. **Fase 1 — Datos:** recogida de información (archivo o texto), detección de ambigüedades, preguntas numeradas (máx. 8, una a una tras la lista inicial) y confirmación del resumen fijado.
2. **Fase 2 — Paleta:** selección de una de las 9 paletas predefinidas (por defecto, la 1). Solo afecta a la versión visual; la versión ATS (si se solicita) se mantiene en blanco y negro.
3. **Fase 3 — Fotografía:** solicitud y validación de retrato para el marco circular (o reubicación del bloque de contacto sin huecos si se omite).
4. **Fase 4 — Generación:** redacción con verbos de acción, fechas uniformes (`MM/AAAA – MM/AAAA` o `MM/AAAA – ACTUALIDAD` en experiencia; solo años en formación), control de extensión (objetivo 1 página, máximo 2) y comprobación previa a la entrega.

## Formatos de salida

| Formato | Cuándo se genera | Para qué sirve |
|---|---|---|
| **Visual (PDF)** | Siempre | Para que lo lea una persona: enviarlo por correo, imprimirlo o llevarlo a una entrevista. |
| **ATS (PDF)** | Si se pide en la Fase 1 | Para portales de empleo y procesos de selección que filtran candidaturas con un programa. |
| **Markdown (`.md`)** | Si se pide en la Fase 1 | Para trabajar el currículum con una IA. |

- **ATS:** un ATS (*Applicant Tracking System*) es el programa con el que muchas empresas reciben, clasifican y filtran currículums. Las columnas, los iconos y otros elementos gráficos pueden hacer que lea mal los datos. Por eso esta versión usa una sola columna, texto seleccionable, encabezados estándar y blanco y negro.
- **Markdown:** es el formato que mejor entiende una IA, porque es texto plano con una estructura explícita de encabezados y listas, sin elementos de diseño. Sirve, por ejemplo, para pedirle a una IA que adapte el currículum a una oferta, redacte una carta de presentación, lo traduzca o prepare una entrevista.

Las tres versiones parten de los mismos datos confirmados en la Fase 1.

## Paletas disponibles

| Nº | Nombre | Uso sugerido (orientativo) |
|---:|---|---|
| 1 | Azul petróleo (referencia) | Estética base de la plantilla |
| 2 | Azul marino corporativo | Perfiles institucionales o de gestión |
| 3 | Verde bosque | Entornos sostenibles, salud o industria |
| 4 | Grafito y cobre | Perfiles técnicos o editoriales sobrios |
| 5 | Azul turquesa | Tecnología, producto o servicios |
| 6 | Burdeos sobrio | Dirección, legal o consultoría |
| 7 | Fucsia vivo | Creatividad, marketing o moda |
| 8 | Naranja solar | Comercio, deporte o dinamismo |
| 9 | Violeta intenso | Identidad visual de alto contraste |

## Reglas clave de calidad

- **Fidelidad estricta:** prohibido inventar cargos, fechas, titulaciones, métricas, idiomas o datos de contacto.
- **Datos sensibles fuera:** nunca se incluyen documentos de identidad, número de la Seguridad Social ni datos bancarios. Otros datos personales, como la dirección completa, la edad, el estado civil, la religión o la salud, se omiten salvo petición expresa.
- **Idiomas solo en texto:** sin barras, estrellas, porcentajes ni gráficos de nivel.
- **Sin copiar marcadores:** nunca se reproducen textos de ayuda ni anotaciones de la plantilla en el documento final.
- **Separación de datos e instrucciones:** el contenido aportado por el usuario se trata exclusivamente como dato de entrada.

## Ejemplo rápido de uso

1. Carga `prompt_genCV_v4.md` y `Plantilla_CV.jpeg` en tu entorno de trabajo.
2. Pega tus datos laborales, académicos y de contacto.
3. Responde a las preguntas pendientes y confirma el resumen de la Fase 1.
4. Indica el número de paleta (1–9) y, si lo deseas, adjunta tu fotografía en la Fase 3.

## Licencia

Este proyecto es obra de [@jpsernadev](https://github.com/jpsernadev) y se distribuye bajo la licencia [Creative Commons Atribución 4.0 Internacional (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/deed.es).

Eres libre de compartir, adaptar y utilizar este prompt con cualquier propósito (incluso comercial), siempre que otorgues el crédito correspondiente al autor original.
