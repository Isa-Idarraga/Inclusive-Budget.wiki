# Análisis Estático de Código – Inclusive Budget

Este documento describe la implementación del análisis estático de código para el proyecto **Inclusive Budget**, desarrollado con Django y PostgreSQL. Esta implementación cumple con los requerimientos establecidos para control de calidad en el código fuente, mediante herramientas estándar de la comunidad Python.

---

## ¿Qué es el análisis estático de código?

Es el proceso de examinar el código fuente **sin ejecutarlo**, con el objetivo de detectar:

- Errores de estilo
- Malas prácticas
- Código duplicado o innecesario
- Violaciones a la guía oficial de estilo Python (PEP8)

Esto permite mantener un código **limpio, uniforme y fácil de mantener**, incluso con varios desarrolladores trabajando simultáneamente.

---

## Herramientas utilizadas

| Herramienta | Descripción |
|-------------|-------------|
| **Flake8**  | Linter para Python que detecta errores de estilo, sintaxis y complejidad. |
| **Black**   | Formateador automático de código que reescribe el código fuente siguiendo estándares estrictos. |

---

## Instalación

Se instalaron las herramientas en el entorno virtual del proyecto mediante:

```bash
pip install flake8 black pre-commit
pip freeze > requirements.txt
```
---

## Configuración de Flake8 
Se creó el archivo `.flake8` en la raíz del proyecto `(junto a manage.py)`:

---

## Justificación y explicación del archivo `.flake8`

El archivo `.flake8` define las reglas que usará la herramienta Flake8 para analizar el código del proyecto. Esta configuración fue diseñada para ser compatible con Django, los estándares de la comunidad Python y el formateador automático **Black**.

A continuación se explica línea por línea:

```ini
[flake8]
max-line-length = 88
extend-ignore = E203, W503
exclude =
    .git,
    .gitignore,
    __pycache__,
    myenv,
    env,
    venv,
    build,
    dist,
    db.sqlite3,
    migrations,
    manage.py
```


`[flake8]`

Inicia la sección de configuración. Esto le indica a Flake8 que las siguientes reglas pertenecen a su configuración principal.

`max-line-length = 88`
* Establece el límite máximo de caracteres por línea en 88.

* El estándar PEP8 sugiere 79, pero Black (el formateador automático que también usamos) trabaja con 88 por defecto.

* Esto evita conflictos entre Flake8 y Black.

`extend-ignore = E203, W503`
Estas dos reglas se ignoran a propósito porque Black las formatea de manera diferente y, si no las ignoramos, Flake8 generaría errores que ya fueron resueltos por Black.

* `E203`: Espacio antes de dos puntos, conflicto directo con cómo Black maneja slices (a[1: -1])

* `W503`: Línea de ruptura antes del operador binario, también contradictorio con Black

Estas reglas no representan un riesgo funcional, y su omisión mejora la integración entre ambas herramientas.

`exclude = ...`
Define qué carpetas o archivos deben ser excluidos del análisis. Esto evita que Flake8 revise código que no requiere análisis, como código generado automáticamente o entornos virtuales.

---

## Resultado esperado

Con esta configuración, Flake8 analiza exclusivamente los archivos fuente del proyecto, omitiendo carpetas y archivos irrelevantes, y evita conflictos con Black, asegurando un análisis efectivo, limpio y consistente.

---

### Esto ayuda a:

* Prevenir errores de estilo antes de subir cambios al repositorio.

* Mantener un estándar unificado en todo el equipo.

* Reducir conflictos de formato en revisión de código (pull requests).

## Uso de Black (formateador automático)

Black se utilizó para aplicar formato estándar en todo el proyecto:

`black .`

Este comando reescribe todo el código siguiendo buenas prácticas sin necesidad de configuración adicional.

---

## Automatización con Pre-commit

Para garantizar que todo el código esté formateado y validado antes de ser guardado en el repositorio, se configuró `pre-commit` para ejecutar *Black* y *Flake8* antes de cada `git commit`.

Archivo `.pre-commit-config.yaml`, luego se instalan los hooks con el comando `pre-commit install`.

A partir de este punto, cada vez que se ejecute `git commit`, las herramientas se ejecutarán automáticamente. Si hay errores, el commit se detiene hasta que se resuelvan.

---

## Proceso aplicado

### 1. Análisis inicial con Flake8

Corremos el comando `flake8`
<img width="984" height="953" alt="image" src="https://github.com/user-attachments/assets/bb279037-4537-4fe2-8c55-8ada25d7c0fe" />

### 2. Formateo automático con Black

Corremos el comando `black .`
<img width="997" height="941" alt="image" src="https://github.com/user-attachments/assets/8fbdb0f1-6cee-4d58-9b31-526a89e93fb2" />
<img width="1001" height="219" alt="image" src="https://github.com/user-attachments/assets/afb7b5b1-852b-4d89-979b-d3d491a51b2c" />

### 3. Verificación final con Flake8

Corremos de nuevo el comando `flake8`
<img width="1001" height="829" alt="image" src="https://github.com/user-attachments/assets/eb06af37-6bc8-4399-9f3a-924b4220820e" />

Hay que tener en cuenta, que black resuelve automáticamente muchos de los errores informados por flake8, pero no todos, hay algunos como se pueden ver en el antes y después de usar black, no se resuelven ya que estos se deben de corregir manualmente, por ejemplo secciones de código muerto tal y como imports que se hacen dentro del código pero que no se terminan usando.

### 4. Verificación del hook de pre-commit

A la hora de hacer un commit flask8 y black se activarán automáticamente antes de realizar el commit y mostraran errores si los hay antes de aceptar el commit.