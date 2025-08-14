## Compartir cambios incompletos entre máquinas y mantener una historia limpia

A veces es necesario mover cambios incompletos desde una máquina a otra para
continuar trabajando, pero sin dejar commits sucios o desordenados en el
historial del repositorio. Esta guía muestra cómo hacerlo usando ramas
temporales y reescribiendo el historial antes de publicar los cambios finales.

### Escenario

- **Máquina A:** donde comienzas a trabajar en cambios aún incompletos.

- **Máquina B:** donde deseas continuar el trabajo y luego limpiar la historia
  de commits antes de hacer `push` final.

---

### 🔁 Paso 1: Crear y subir una rama temporal desde Máquina A

1. Como los cambios están incompletos, conviene aislarlos en una rama temporal.
   Esto evita afectar la rama principal y permite trabajar libremente.

```bash
git checkout -b wip/cambios-pendientes
```

2. Agrega y haz commit de los archivos que quieras subir:

```bash
git add .
git commit -m "wip: Cambios incompletos"
```

3. Sube la rama al repositorio remoto:

```bash
git push -u origin wip/cambios-pendientes
```

> 💡 La opción `-u` enlaza esta rama local con la rama remota, lo cual facilita
> futuros `git push` y `git pull` sin tener que especificar el nombre del
> remoto o la rama cada vez.

---

### 🔄 Paso 2: Recuperar la rama en Máquina B

Desde la segunda máquina:

1. Primero, actualiza las referencias al repositorio remoto:

```bash
git fetch -p
```

> 💡 El flag `-p` (`--prune`) elimina las referencias locales a ramas remotas
> que ya no existen en el repositorio remoto.

2. Cambia a la rama temporal:

```bash
git checkout wip/cambios-pendientes
```

---

### 🔧 Paso 3: Revertir el commit pero mantener los cambios

1. Para rehacer los commits y mantener una historia limpia, es útil "deshacer"
   los commits anteriores pero sin perder el trabajo hecho:

```bash
git reset HEAD^
```

> ✅ Esto revierte el último commit pero **deja todos los cambios en tu área de
> trabajo**, listos para reorganizarlos, modificarlos o dividirlos en commits
> más claros.

---

### ✅ Paso 4: Organizar los commits y subir los cambios limpios

Una vez que termines los cambios:

1. Agrega los archivos que quieras incluir:

```bash
git add .
```

2. Realiza uno o varios commits bien estructurados:

```bash
git commit -m "Mensaje descriptivo del commit"
```

3. Sube los cambios reescritos al repositorio remoto (forzando el sobrescribir
   la historia anterior):

```bash
git push --force
```

> ⚠️ Usa `--force` con precaución: este comando sobrescribe la historia de la
> rama remota. Está bien usarlo en este contexto porque estás trabajando en una
> rama temporal que solo tú estás utilizando.

---

### 🧹 Extra: Limpieza (opcional)

Una vez finalizado el trabajo y si decides integrar los cambios a la rama
principal (`main`, `develop`, etc.), puedes hacer un **merge**. Luego, elimina
la rama temporal local y remota:

```bash
git branch -d wip/cambios-pendientes       # Elimina la rama local
git push origin --delete wip/cambios-pendientes  # Elimina la rama remota
```

