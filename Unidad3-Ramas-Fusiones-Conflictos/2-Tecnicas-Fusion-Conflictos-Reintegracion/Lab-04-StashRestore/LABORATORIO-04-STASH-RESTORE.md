# 🆘 LABORATORIO 04: Git Stash y Restore (Recuperación Forense)

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Laboratorio:** 04  
**Duración:** 20-25 minutos  
**Nivel:** Intermedio  
**Prerequisito:** Labs 02-03

---

## 🎯 Objetivo

Dominar herramientas de salvamento:
1. **Git Stash** — Guardar trabajo incompleto
2. **Git Restore** — Deshacer cambios
3. **Git RM --Cached** — Eliminar fugas de datos

---

## 📋PARTE 1: Git Stash (Guardar Trabajo)

### PASO 1: Crear Proyecto Base

```powershell
cd "C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion\laboratorios-practicos"

mkdir lab04-stash-restore
cd lab04-stash-restore

git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"

# Archivo inicial
@"
// app.js - Aplicación Principal

class Application {
    constructor() {
        this.name = 'MyApp';
        this.version = '1.0.0';
    }

    start() {
        console.log('App iniciada');
    }
}

module.exports = Application;
"@ | Out-File app.js

git add app.js
git commit -m "init: crear aplicación base"
```

### PASO 2: Crear Rama Feature

```powershell
git switch -c feature/notifications

# Empezar a desarrollar (sin terminar)
@"
// app.js - Aplicación Principal

class Application {
    constructor() {
        this.name = 'MyApp';
        this.version = '1.0.0';
        this.notifications = [];  # NUEVO - Sin terminar
    }

    start() {
        console.log('App iniciada');
    }

    # NUEVO - Método incompleto
    addNotification(message) {
        // TODO: Implementar
        this.notifications.push({
            message,
            timestamp: new Date()
        });
    }
}

module.exports = Application;
"@ | Out-File app.js
```

### PASO 3: Escenario: Piden Hotfix Urgente

```powershell
# Estado actual: cambios sin guardar en feature/notifications
git status
```

**Resultado:**
```
On branch feature/notifications
Changes not staged for commit:
  modified:   app.js
```

### PASO 4: Guardar Trabajo con Stash

```powershell
# Guardar trabajo incompleto
git stash push -m "WIP: notifications system - half done"

# Verificar que está limpio
git status
```

**Resultado:**
```
On branch feature/notifications
nothing to commit, working tree clean
```

### PASO 5: Hacer Hotfix en Main

```powershell
# Cambiar a main
git switch main

# Arreglar bug urgente
@"
// app.js - Aplicación Principal

class Application {
    constructor() {
        this.name = 'MyApp';
        this.version = '1.0.1';  # Incremento de versión (hotfix)
    }

    start() {
        console.log('App iniciada - versión 1.0.1');
    }
}

module.exports = Application;
"@ | Out-File app.js

git add app.js
git commit -m "hotfix: corregir versión crítica"
```

### PASO 6: Ver Stashes Guardados

```powershell
git stash list
```

**Resultado:**
```
stash@{0}: WIP: notifications system - half done
```

### PASO 7: Recuperar Trabajo Guardado

```powershell
# Volver a rama feature
git switch feature/notifications

# Recuperar trabajo
git stash pop

# O ver primero sin aplicar
# git stash show -p stash@{0}
```

**Resultado:**
```
On branch feature/notifications
Changes not staged for commit:
  modified:   app.js
```

### PASO 8: Continuar Desarrollo

```powershell
# El código incompleto está de vuelta
cat app.js

# Continuar completando
@"
// app.js - Aplicación Principal

class Application {
    constructor() {
        this.name = 'MyApp';
        this.version = '1.0.0';
        this.notifications = [];
    }

    start() {
        console.log('App iniciada');
    }

    addNotification(message) {
        this.notifications.push({
            message,
            timestamp: new Date(),
            read: false
        });
        console.log('Notificación agregada');
        return this.notifications.length;
    }

    getNotifications() {
        return this.notifications;
    }
}

module.exports = Application;
"@ | Out-File app.js

# Completar el commit
git add app.js
git commit -m "feat: implement notifications system"
```

---

## 📋 PARTE 2: Git Restore (Deshacer Cambios)

### PASO 9: Escenario de Error

```powershell
# Hacer un cambio malo
@"
// ERROR AQUÍ - CAMBIO MALO
console.log('DEBUGGING - Línea que no debería estar');

// app.js - Aplicación Principal

class Application {
    // ... resto del código
}
"@ | Out-File app.js

# Ver el daño
cat app.js
git diff
```

### PASO 10: Deshacer Cambio con Restore

```powershell
# Deshacer cambio (restaurar a versión del commit)
git restore app.js

# Verificar que se deshizo
cat app.js
git status
```

**Resultado:**
```
working tree clean
```

### PASO 11: Restaurar Archivo Específico

```powershell
# Crear múltiples archivos
echo "Código 1" > file1.js
echo "Código 2" > file2.js
echo "Código 3" > file3.js

git add .
git commit -m "docs: agregar archivos de prueba"

# Modificar todos
echo "MODIFICADO 1" > file1.js
echo "MODIFICADO 2" > file2.js
echo "MODIFICADO 3" > file3.js

# Restaurar SOLO file1.js
git restore file1.js

# Ver resultado
git diff
```

**Resultado:**
```
file2.js y file3.js aún modificados
file1.js restaurado (limpio)
```

---

## 📋 PARTE 3: Git RM --Cached (Eliminar Datos Sensibles)

### PASO 12: Escenario: Fugas de Datos

```powershell
# Accidentalmente agregar archivo secreto
@"
AWS_KEY=AKIAIOSFODNN7EXAMPLE
AWS_SECRET=wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY
DB_PASSWORD=superSecurePassword123
"@ | Out-File secretos.txt

# Agregado sin querer
git add secretos.txt
git commit -m "whoops: commit secreto por error" 😱
```

### PASO 13: Eliminar del Historial (Sin Borrar Localmente)

```powershell
# Elimina del repositorio pero lo DEJA en tu PC
git rm --cached secretos.txt

# Agregarlo al .gitignore
echo "secretos.txt" >> .gitignore

# Nuevo commit para limpiar
git add .gitignore
git commit -m "security: remove secrets from tracking"

# Verificar que archivo local aún existe
ls secretos.txt
cat secretos.txt  # El contenido sigue aquí
```

**Resultado:**
```
secretos.txt existe localmente pero NO está en Git
```

### PASO 14: Verificar Limpieza

```powershell
git log --oneline

# Ver que el commit anterior AÚN contiene secretos en historial
git show abc1234:secretos.txt  # ⚠️ Los datos aún están en ese commit

# Para eliminar completamente del historial, necesitarías BFG o git-filter-branch
# Eso es más avanzado y no se cubre en este lab
```

---

## 🔄 Operaciones Avanzadas

### Aplicar Stash Sin Eliminarlo

```powershell
# Por defecto, `stash pop` elimina el stash
# Para mantenerlo:
git stash apply stash@{0}

# Ver lista
git stash list  # Sigue aquí
```

### Eliminar Stash Específico

```powershell
git stash drop stash@{0}

# O limpiar todos
git stash clear
```

### Restaurar Archivo a Commit Específico

```powershell
# Restaurar file.js como estaba en commit abc1234
git restore --source=abc1234 file.js
```

---

## 📊 Resumen de Comandos

| Comando | Propósito | Cuándo |
|---------|-----------|--------|
| `git stash push -m "msg"` | Guardar trabajo incompleto | Necesitas cambiar de rama urgentemente |
| `git stash pop` | Recuperar y eliminar stash | Terminar trabajo guardado |
| `git stash apply` | Recuperar sin eliminar | Aplicar en múltiples lugares |
| `git stash list` | Ver stashes guardados | Recordar qué guardaste |
| `git restore archivo` | Deshacer cambios | Deshacer edición local |
| `git restore --source=commit archivo` | Restaurar versión anterior | Recuperar archivo borrado |
| `git rm --cached archivo` | Eliminar de Git sin borrar | Descubrir fuga de datos |

---

## 📸 Entregable

**Captura de pantalla requerida:** `lab04-stash-recuperacion.png`

Mostrar:
```powershell
git stash list
git log --oneline
```

O terminal con:
```
stash@{0}: WIP: notifications system
$ git log mostrando hotfix y feature commits
```

---

## 💡 Conceptos Clave

### Stash = "Esconder"
Guarda cambios sin commitearse. Perfecta para interrupciones.

### Pop vs Apply
- **pop**: recupera y elimina stash
- **apply**: recupera sin eliminar (más seguro)

### Restore = "Deshacer"
Devuelve archivo a estado anterior sin usar commits.

### Fugas de Datos
Si commiteaste secretos:
1. `git rm --cached archivo`
2. Agregar a `.gitignore`
3. Hacer commit de limpieza
4. **Nota:** El dato SIGUE en ese commit del historial (se necesita BFG para limpieza profunda)

---

## ✅ Validación Final de Toda la Unidad

Después de los 4 labs (00-03), ejecuta:

```powershell
# Mostrar todos los DAGs de todos los labs
ls -Recurse -Include "config.txt", "README.md" | ForEach-Object {
    $dir = Split-Path $_.FullName
    Write-Host "`n📁 $dir"
    cd $dir
    git log --all --oneline --graph
}
```

---

## 🎓 Competencia Final

✅ Resolviste conflictos  
✅ Hiciste merges 3-way  
✅ Limpiaste historial con rebase  
✅ Guardaste trabajo con stash  
✅ Deshiciste cambios con restore  
✅ Eliminaste datos sensibles  

**¡DOMINAS TÉCNICAS DE FUSIÓN, CONFLICTOS Y REINTEGRACIÓN!**

---

## 📝 Próximos Pasos

Después de estos 4 labs, puedes:

1. **Pull Requests** — Proponer cambios en GitHub
2. **Code Review** — Revisar PRs de otros
3. **Merge Strategies** — Entender squash, rebase, ff-only
4. **GitHub Actions** — Automatizar tests en push

---

**Lab 04 Completado.** ✅

**TODA LA UNIDAD 2 COMPLETADA.** 🎉
