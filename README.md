# avworks-formacion.github.io

Portada de los materiales de formación de **avworks-formacion**: un sitio estático que enlaza los
proyectos de docencia para el empleo publicados con GitHub Pages.

- **Sitio:** <https://avworks-formacion.github.io/>
- **Proyecto publicado:** <https://avworks-formacion.github.io/ssce0110/> — SSCE0110 · Docencia de la
  Formación Profesional para el Empleo
- **Autoría:** Aj Fonts · Andalucía · 2026

## Cómo funciona

| Ajuste | Valor |
|---|---|
| Repositorio | `avworks-formacion/avworks-formacion.github.io` (sitio de organización) |
| Origen | Rama `main`, carpeta raíz (`/`) |
| Portada | `index.html` |
| Página de error | `404.html` |
| `.nojekyll` | Presente en la raíz |
| Dominio propio | Ninguno: la URL es la de GitHub |

Cada proyecto vive en **su propio repositorio** y se publica en `/<nombre-del-proyecto>/`. Este
repositorio solo contiene la portada: es el sitio de organización, no un contenedor de proyectos.

Si algún día se quiere un dominio propio, se añade un `CNAME` en la raíz y se apunta el DNS a Pages.
Mientras no exista ese archivo, ni esta portada ni los proyectos heredan dominio alguno.

## Qué no se publica

El repositorio es público y Pages sirve `main` tal cual, así que aquí solo entra material propio o
documentación oficial ya publicada (BOE, Junta de Andalucía, fichas de certificados). Nunca:

- manuales, libros, muestras o solucionarios de editorial;
- documentación del centro que no sea propia;
- datos personales o del alumnado (domicilios, rutas, teléfonos, evaluaciones nominales);
- copias de seguridad del portfolio.

Si algo privado llegara a subirse, `git rm` no lo borra del histórico: hay que reescribirlo.

## Uso local

Los dos archivos son estáticos: abre `index.html` con doble clic y navega. No hay build ni dependencias.

---

<sub>Última revisión: 02/12/2026 · Aj Fonts · Andalucía · 2026</sub>
