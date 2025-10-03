# Actividad 7: Explorando estrategias de fusión en Git


## Ejercicios Guiados 

### A) Evitar (o no) `--ff`

**¿Cuándo evitarías `--ff` en un equipo y por qué?**

Se debería evitar el Fast-forward (`--ff`) cuando se trabaja en equipos o en proyectos que requieren un historial auditable.

---

### B) Trabajo en equipo con `--no-ff`

**¿Qué ventajas de trazabilidad aporta? ¿Qué problemas surgen con exceso de merges?**

El uso de `git merge --no-ff` (No-fast-forward) fuerza la creación de un Merge Commit, lo que aporta las siguientes ventajas:

El merge commit es un nodo que registra  la fecha, la persona y el mensaje del momento de la integración.

Mantiene el historial de la rama de funcionalidad intacto (incluyendo sus commits intermedios) y lo conecta directamente a main. Esto facilita revertir o auditar la funcionalidad completa.

#### Problemas con Exceso de Merges (Merge Hell):

El principal problema es la contaminación del historial. Un uso excesivo de merge commits crea un **historial en zigzag** difícil de leer y que oculta la línea principal de desarrollo. Esto afecta la capacidad de entender rápidamente la secuencia de features implementadas.

---

### C) Squash con muchos commits

**¿Cuándo conviene? ¿Qué se **pierde** respecto a merges estándar?**

El *Squash* es ideal para mantener la rama main limpia y enfocada en el valor final, especialmente cuando una rama de funcionalidad tiene muchos commits de trabajo en progreso (WIP), fixes menores o pruebas fallidas. El squash los condensa en un único commit significativo.

#### ¿Qué se pierde respecto a merges estándar?

Se pierde el historial de commits intermedios de la rama de funcionalidad. Si es necesario auditar exactamente cómo se construyó la funcionalidad paso a paso, esa información no estará en el historial de main. La rama de funcionalidad queda  flotando en el historial, perdiendo el enlace directo en el DAG al punto donde fue integrada.

---

### Conflictos Reales con No-fast-forward

**¿Qué pasos adicionales hiciste para resolverlo? ¿Qué prácticas (convenciones, PRs pequeñas, tests) lo evitarían?**

Para resolver el conflicto tras ejecutar `git merge --no-ff feature-update`, tuve que:
* Abrir el archivo `index.html` y localizar las secciones delimitadas por `<<<<<<< HEAD`, `=======` y `>>>>>>> feature-update`.
* Eliminar los marcadores y editar el contenido para crear la versión final y coherente del código (ej.: `<h1>Proyecto CC3S2 (Versión Final)</h1>`).
* Usar `git add index.html` para indicar que el archivo está listo.
* Usar `git commit` para finalizar elmerge commit.

#### Prácticas para Evitar Conflictos:

Las mejores prácticas para minimizar conflictos serían Pull Requests (PRs) pequeñas, convenciones de Nomenclatura/Organizaciónos y nla integración continua.

---

### Comparar Historiales tras cada Método

**¿Cómo se ve el DAG en cada caso? ¿Qué método prefieres para: trabajo individual, equipo grande, repos con auditoría estricta?**


#### Visualización del DAG:

1.  Fast-forward Se ve como una línea recta única. 
2.  No-fast-forward Se ve como un grafo de árbol. La rama de funcionalidad bifurca, y el merge commit con dos padres actúa como el punto de unión, preservando la estructura del desarrollo paralelo.
3.  Squash Se ve casi como el FF, pero la rama de funcionalidad se desconecta. 

#### Preferencia de Método:

 **Trabajo Individual**  **Fast-forward**
 **Equipo Grande**  **No-fast-forward** 
 **Auditoría Estricta**  **No-fast-forward** 

---

### Revertir una Fusión (Solo si HEAD es un merge commit)

**¿Cuándo usar `git revert` en vez de `git reset`? ¿Impacto en un repo compartido con historial público?**

* `git revert`: Se usa para deshacer commits creando nuevos commits. No modifica el historial existente. Es la herramienta segura para un historial público.
* `git reset`: Se usa para modificar/reescribir el historial al mover el puntero de la rama hacia atrás. Solo debe usarse en commits locales.

#### Impacto en un Repo Compartido:

Usar `git revert` es la práctica estándar en un repositorio compartido (público) porque los colaboradores no tendrán problemas para sincronizar, ya que no se han eliminado commit que ellos ya poseendad.

### F) Sesgos de Resolución y Normalización 

Usé la opción -X ours al ejecutar `git merge -X ours feature-x`. Esto le indica al resolvedor de Git que, en caso de conflicto, resuelva automáticamente manteniendo la versión del archivo que está en la rama actual (main o ours), e ignorando las modificaciones de la rama que se intenta fusionar.