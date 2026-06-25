¡De una, parcero! Aquí tienes el archivo `README.md` perfecto para el repositorio de tu proyecto **Cafetería AromaCampus**. Está diseñado con una estructura impecable, limpio, scannable y cumpliendo estrictamente con todas las especificaciones técnicas y de Git/GitHub que te piden.

---

```markdown
# ☕ Cafetería AromaCampus — Sistema de Gestión de Productos

¡Bienvenido al repositorio oficial de **AromaCampus**! Este proyecto es un sistema ágil diseñado para el registro y gestión de nuestra variedad de café artesanal y personalizado. La plataforma utiliza almacenamiento local en formato JSON y un riguroso flujo de control de versiones con Git y GitHub para garantizar la trazabilidad de todo el desarrollo.

---

## 📋 Características del Proyecto

El sistema permite administrar de manera completa el menú de cafés mediante un módulo CRUD (Crear, Leer, Actualizar, Borrar) con las siguientes especificaciones:

*   **Información Básica por Producto:**
    *   Nombre del café.
    *   Descripción del origen o notas de sabor.
    *   Precio ($COP).
    *   Nivel de tostado (`ligero`, `medio`, `oscuro`).
    *   Disponibilidad (`en stock` / `sin stock`).
*   **Almacenamiento:** Base de datos ligera e integrada localmente en un archivo `products.json`.

---

## 🛠️ Instrucciones de Configuración y Uso

### 1. Clonar el repositorio
Para descargar el proyecto a tu entorno local, ejecuta el siguiente comando en la terminal:
```bash
git clone [https://github.com/tu-usuario/AromaCampus.git](https://github.com/tu-usuario/AromaCampus.git)
cd AromaCampus

```

### 2. Estructura del Archivo JSON (`products.json`)

El sistema lee y escribe los datos en un archivo estructurado de la siguiente manera. Asegúrate de mantener este formato al agregar registros manualmente:

```json
[
  {
    "id": 1,
    "nombre": "Café Origen Santander",
    "descripcion": "Notas a chocolate amargo y cítricos suaves.",
    "precio": 18000,
    "tostado": "medio",
    "disponibilidad": "en stock"
  }
]

```

### 3. Ejecución del Módulo

*(Nota: Aquí puedes agregar el comando de ejecución dependiendo del lenguaje asignado, por ejemplo: `node index.js` o `python app.py`)*

---

## 🔄 Flujo de Trabajo en Git y GitHub

Para este desarrollo se implementó una estrategia de ramificación basada en funcionalidades de manera organizada:

### 🌿 Ramas Utilizadas

* `main`: Rama de producción con código 100% estable.
* `feature/add-coffee`: Desarrollo del formulario e ingreso de nuevos tipos de café.
* `feature/edit-coffee`: Lógica para la edición de precios, tostados y disponibilidad.
* `feature/delete-coffee`: Funcionalidad para dar de baja o eliminar productos descontinuados.

### 🔀 Pull Requests (PRs) y Code Review

Cada funcionalidad fue integrada a la rama `main` mediante un Pull Request que requirió:

1. Descripción clara de los cambios introducidos.
2. Pasar la validación automática de formato.
3. Aprobación obligatoria (Code Review) de al menos un compañero de equipo antes de realizar el *merge*.

### 🏷️ Lanzamiento

Al finalizar y estabilizar el desarrollo de todas las características, se generó un Tag de Git para marcar la primera versión oficial de producción:

* **Tag:** `v1.0.0`

---

## 💥 Documentación de Resolución de Conflictos

Durante la integración de las ramas `feature/add-coffee` y `feature/edit-coffee`, se simuló un conflicto de fusión en el archivo `products.json` debido a la modificación simultánea de las mismas líneas de código.

### 📝 Proceso de Solución:

1. Al intentar realizar el merge, Git detuvo el proceso indicando líneas conflictivas con las marcas `<<<<<<< HEAD`, `=======` y `>>>>>>>`.
2. Se abrió el archivo en el editor de código para analizar ambas propuestas.
3. **Solución adoptada:** Se unificaron de forma manual los registros de café de ambas ramas, asegurando que ninguno se borrara y manteniendo la sintaxis correcta de JSON.
4. Se limpiaron las marcas de conflicto, se ejecutó un `git add products.json`, se realizó el commit descriptivo correspondiente (`fix: resuelve conflicto en products.json unificando cafés`) y se finalizó el push con éxito.

---

## 🤖 Automatización y Gestión del Proyecto

* **GitHub Actions:** Se configuró un workflow en `.github/workflows/validate-json.yml` que se dispara automáticamente con cada *Push* o *Pull Request*. Este flujo valida que el archivo `products.json` mantenga un formato válido, impidiendo la fusión de código roto.
* **Issues y Kanban:** El proyecto se estructuró dividiendo el trabajo en **4 Issues iniciales** rastreados mediante un tablero de GitHub Projects (estilo Kanban) con las columnas: *To Do*, *In Progress*, y *Done*:
1. `Issue #1`: Configurar estructura base de datos local JSON.
2. `Issue #2`: Desarrollar módulo para añadir nuevos tipos de café.
3. `Issue #3`: Implementar funcionalidad de edición de productos.
4. `Issue #4`: Crear sistema de eliminación de cafés descontinuados.



---

☕ *Desarrollado para Cafetería AromaCampus - 2026.*

```

---
