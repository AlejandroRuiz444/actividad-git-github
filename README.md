# Actividad de inicio de semestre: Git y GitHub

Repositorio público de la actividad de **Git y GitHub** de *Aplicativos Móviles* (UTP).

- **Autor:** [AlejandroRuiz444](https://github.com/AlejandroRuiz444)
- **Proyecto del curso:** [AppLaboratorio (VitaLab)](https://github.com/AlejandroRuiz444/AppLaboratorio), la app Android que desarrollo en el semestre.

## Cómo se hizo este ejercicio (transparencia)

Lo realicé con ayuda de **Claude Code** (una IA), que ejecutó los comandos en mi computador mientras explicaba qué hace cada uno. Cada commit lleva la línea `Co-Authored-By: Claude` para que quede a la vista.

Es el **flujo básico de Git y GitHub** (`init`, `add`, `commit`, `branch`, `merge`, `push` y `clone`). No afirmo que sea idéntico al ejercicio exacto del video tutorial: no lo reproduje paso a paso.

## Qué se hizo, paso a paso

| # | Comando | Qué hace |
|---|---|---|
| 1 | `git init -b main` | Crea el repositorio local con la rama principal `main` |
| 2 | `git config user.name` / `user.email` | Define quién firma los commits (se usó el correo *noreply* de GitHub para no publicar el correo personal) |
| 3 | `git status` | Muestra el estado: el archivo nuevo aparece «sin seguimiento» |
| 4 | `git add README.md` y `git commit -m "..."` | Prepara el archivo y guarda el **primer commit** |
| 5 | `git add comandos-git.md`, `git diff --cached --stat`, `git commit` | Segundo commit: un glosario de comandos básicos |
| 6 | `git switch -c rama-ejemplo` | Crea una **rama** para trabajar sin tocar `main` |
| 7 | `git commit` dentro de la rama | Agrega `ejemplo-rama.md` solo en esa rama |
| 8 | `git switch main` y `git merge --no-ff rama-ejemplo` | Vuelve a `main` y **fusiona** la rama (queda un commit de fusión visible en el historial) |
| 9 | `gh repo create --public --source=. --push` | Crea el repositorio **público** en GitHub y sube `main` |
| 10 | `git push origin rama-ejemplo` | Sube también la otra rama |
| 11 | `git clone <url>` | Descarga una copia del repositorio; se usó para comprobar que se puede clonar |
| 12 | `git log --oneline --graph --decorate --all` | Muestra el historial con el grafo de ramas |

## Conceptos

| Concepto | Qué significa |
|---|---|
| **Repositorio** | Carpeta de un proyecto con todo su historial de cambios |
| **Commit** | «Foto» guardada del proyecto, con un mensaje que explica el cambio |
| **Rama** (*branch*) | Línea de trabajo paralela para probar cambios sin afectar la versión principal |
| **Merge** | Unir los cambios de una rama en otra |
| **Remoto** (*remote*) | Copia del repositorio alojada en GitHub (`origin`) |
| **Push / Pull** | Subir commits a GitHub / traer los cambios nuevos desde GitHub |
| **Clone** | Descargar una copia completa de un repositorio |
| **Público / privado** | Quién puede ver el repositorio; este es público |

## Dónde ver el resultado

- Historial de commits: <https://github.com/AlejandroRuiz444/actividad-git-github/commits/main>
- Ramas: <https://github.com/AlejandroRuiz444/actividad-git-github/branches>
- Archivos: [`comandos-git.md`](comandos-git.md) (glosario) y [`ejemplo-rama.md`](ejemplo-rama.md) (creado en la rama y fusionado).
