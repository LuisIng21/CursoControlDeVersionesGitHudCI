# 🔀 TÉCNICAS DE FUSIÓN, CONFLICTOS Y REINTEGRACIÓN

**Unidad:** 3 - Ramas, Fusiones y Conflictos  
**Módulo:** 2-Tecnicas-Fusion-Conflictos-Reintegracion  
**Nivel:** Intermedio → Avanzado  
**Fecha:** 26/05/2026  

---

## 📚 Introducción

Este módulo te introduce en la **arquitectura topológica de grafos Git (DAG)** y cómo dominar las tres operaciones más críticas para un desarrollador profesional:

1. **Fast-Forward Merges** — La fusión limpia sin complicaciones
2. **3-Way Merges** — La fusión cuando los historiales divergen
3. **Rebase** — La máquina del tiempo para reescribir historia local

---

## 🎯 Objetivos del Módulo

✅ Entender cuándo usar merge vs rebase  
✅ Resolver conflictos manualmente en VS Code  
✅ Ejecutar merge con 3-way commits  
✅ Dominar rebase sin romper ramas públicas  
✅ Usar git stash para interrupciones urgentes  
✅ Recuperar archivos con git restore  
✅ Visualizar el DAG completo con git log --graph  

---

## 📋 Estructura del Módulo

```
2-Tecnicas-Fusion-Conflictos-Reintegracion/
├── GUIA-TECNICAS-FUSION.md ................. Este archivo
├── LABORATORIO-00-FASTFORWARD.md .......... Lab: Fusión sin conflictos
├── LABORATORIO-01-3WAY-MERGE.md ........... Lab: Fusión con divergencia
├── LABORATORIO-02-CONFLICTOS.md ........... Lab: Resolver conflictos
├── LABORATORIO-03-REBASE.md ............... Lab: Rebase y DAG lineal
├── LABORATORIO-04-STASH-RESTORE.md ....... Lab: Stash y recuperación
└── laboratorios-practicos/ ................. Directorios de ejecución
    ├── lab00-fastforward/
    ├── lab01-3way-merge/
    ├── lab02-conflictos/
    ├── lab03-rebase/
    └── lab04-stash-restore/
```

---

## 🚀 PASO 0: Preparación del Directorio Maestro

Antes de comenzar cualquier laboratorio, necesitas un espacio limpio y organizado.

### Windows (PowerShell)

```powershell
# Navega al directorio de unidad 3
cd "C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion"

# Crea directorio maestro para experimentos
mkdir laboratorios-practicos
cd laboratorios-practicos

# Verifica
Get-Location
```

### macOS / Linux (Bash)

```bash
cd ~/ruta/a/Unidad3/2-Tecnicas-Fusion-Conflictos-Reintegracion
mkdir laboratorios-practicos
cd laboratorios-practicos
pwd
```

**Resultado esperado:**
```
C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion\laboratorios-practicos
```

---

## 🔧 PASO 1: Configuración Base y el Escudo Protector (`.gitignore`)

Antes de aislar características, todo proyecto profesional debe nacer con reglas estrictas de exclusión.

### 1.1 Inicializar Repositorio

```powershell
mkdir lab00-fastforward
cd lab00-fastforward
git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"
```

**Verificación:**
```powershell
ls -la  # Debe mostrar carpeta .git/
git status  # Debe mostrar "On branch main"
```

### 1.2 Crear `.gitignore` (El Escudo)

```powershell
@"
# Archivos Sensibles
claves.txt
credenciales.json
.env
.env.local

# Basura de Sistema
node_modules/
dist/
build/
.DS_Store
Thumbs.db

# IDEs
.vscode/
.idea/
*.swp
*.swo
"@ | Out-File .gitignore
```

**Verificar:**
```powershell
cat .gitignore
```

### 1.3 Crear Estructura Inicial

```powershell
@"
<!DOCTYPE html>
<html>
<head>
    <title>Lab 00: Fast-Forward</title>
</head>
<body>
    <h1>Bienvenido a Git</h1>
    <p>Este proyecto demuestra Fast-Forward Merge.</p>
</body>
</html>
"@ | Out-File index.html

@"
# Proyecto Lab 00
Demostración de Git Fast-Forward Merge
"@ | Out-File README.md
```

### 1.4 Commit Base

```powershell
git add .
git commit -m "init: estructura base con .gitignore"
```

**Resultado esperado:**
```
[main (root-commit) abc1234] init: estructura base con .gitignore
 3 files changed, 25 insertions(+)
 create mode 100644 .gitignore
 create mode 100644 index.html
 create mode 100644 README.md
```

---

## 🌿 PASO 2: Aislamiento (Branches) e Integración Limpia (Fast-Forward)

La regla de oro de la industria: **nunca programar directamente en `main`**.

### 2.1 Crear Rama Feature

```powershell
# Crear y cambiar a rama nueva
git switch -c feature/login

# Verificar que estás en la rama correcta
git branch
```

**Resultado:**
```
  main
* feature/login  ← asterisco indica rama actual
```

### 2.2 Desarrollar en la Rama

```powershell
# Crear archivo login.html
@"
<!DOCTYPE html>
<html>
<head>
    <title>Login Module</title>
</head>
<body>
    <h1>Sistema de Login</h1>
    <form>
        <input type="email" placeholder="Email" />
        <input type="password" placeholder="Password" />
        <button>Ingresar</button>
    </form>
</body>
</html>
"@ | Out-File login.html

# Hacer commit
git add login.html
git commit -m "feat: agregar módulo de login"
```

**Estado:**
```
main (root-commit) ────────────────┐
                                   │
feature/login ─────────────────────● (feat: agregar módulo)
```

### 2.3 Integración Fast-Forward

```powershell
# Volver a main
git switch main

# Fusionar feature/login
git merge feature/login
```

**Resultado esperado (Fast-Forward):**
```
Updating abc1234..def5678
Fast-forward
 login.html | 15 +++++++++
 1 file changed, 15 insertions(+)
```

**El puntero `main` simplemente se movió hacia adelante:**
```
main ────────────────────────────────●
feature/login ────────────────────────● (mismo commit)
```

### 2.4 Visualizar el Historial

```powershell
git log --oneline
```

**Resultado:**
```
def5678 feat: agregar módulo de login
abc1234 init: estructura base con .gitignore
```

✅ **¡Historial perfectamente lineal sin merge commits!**

---

## 🔀 PASO 3: Divergencia y Estrategias de Reintegración

Cuando múltiples desarrolladores trabajan simultáneamente, los historiales divergen. Aquí aprenderás dos estrategias fundamentales.

### 3.1 Crear Divergencia (Simulación de Equipo)

```powershell
# Crear rama dashboard mientras feature/login avanza
git switch -c feature/dashboard

# Hacer cambios
@"
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard</title>
</head>
<body>
    <h1>Panel de Control</h1>
    <p>Información del usuario</p>
</body>
</html>
"@ | Out-File dashboard.html

git add dashboard.html
git commit -m "feat: agregar dashboard básico"
```

**Estado actual:**
```
                   feature/dashboard ●
                                    /
main ────────●──────────────────────
           /
feature/login ─────────────────────●
```

### 3.2 Simular Cambios en `main` (Otro Desarrollador)

```powershell
# Volver a main y simular cambios
git switch main

# Agregar estilos
@"
body {
    font-family: Arial, sans-serif;
    margin: 20px;
}
h1 {
    color: #333;
}
"@ | Out-File style.css

git add style.css
git commit -m "chore: agregar estilos CSS"
```

**Estado ahora:**
```
                   feature/dashboard ●
                                    /
main ──────●────────●────────────────
         /         /
feature/login    feature/...
```

### 3.3 ESTRATEGIA A: 3-Way Merge (El Distribuidor Vial)

```powershell
# Ahora intentamos fusionar dashboard a main
git merge feature/dashboard
```

**Resultado esperado (conflicto de editor):**
```
Merge made by the 'ort' strategy.
 dashboard.html | 10 ++++++++
 1 file changed, 1 insertion(+)
```

O si hay conflicto en editor (Vim):
```
# Se abre editor de texto
# Escribir: :wq
# Presionar Enter
```

**Estado después de 3-Way Merge:**
```
                   feature/dashboard ●
                                    /│\
main ──────●────────●────────────────●  ← Merge Commit
         /         /
feature/login    style.css
```

**Visualizar merge:**
```powershell
git log --oneline --graph --all
```

```
*   abc9999 Merge branch 'feature/dashboard' into main
|\
| * def8888 feat: agregar dashboard básico
* | xyz7777 chore: agregar estilos CSS
|/
* abc1234 init: estructura base con .gitignore
```

✅ **La "burbuja" o intersección topológica indica un 3-Way Merge**

---

## 💥 PASO 4: Crisis y Resolución de Conflictos

Cuando dos ramas modifican la misma línea del mismo archivo, Git pide intervención humana.

### 4.1 Crear Conflicto Intencional

```powershell
# En rama feature/payment
git switch -c feature/payment

# Modificar index.html
@"
<!DOCTYPE html>
<html>
<head>
    <title>Proyecto - Payment Version</title>
</head>
<body>
    <h1>Sistema de Pagos Integrado</h1>
    <p>Procesa transacciones de forma segura</p>
</body>
</html>
"@ | Out-File index.html

git add index.html
git commit -m "feat: agregar sistema de pagos"
```

### 4.2 Crear Cambios Conflictivos en `main`

```powershell
# Volver a main
git switch main

# Modificar el MISMO archivo
@"
<!DOCTYPE html>
<html>
<head>
    <title>Proyecto - Main Version</title>
</head>
<body>
    <h1>Bienvenido a Nuestro Sitio</h1>
    <p>Contenido principal mejorado</p>
</body>
</html>
"@ | Out-File index.html

git add index.html
git commit -m "docs: actualizar contenido principal"
```

### 4.3 Intentar Merge (¡CONFLICTO!)

```powershell
git merge feature/payment
```

**Resultado (CONFLICTO):**
```
Auto-merging index.html
CONFLICT (content): Merge conflict in index.html
Automatic merge failed; fix conflicts and then commit the result.
```

### 4.4 Resolución Manual en VS Code

```powershell
# Abrir VS Code
code index.html

# O ver el contenido
cat index.html
```

**Contenido del archivo con conflicto:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Proyecto - <!-- CONFLICTO AQUI!
<<<<<<< HEAD
    Main Version
=======
    Payment Version
>>>>>>> feature/payment
</title>
</head>
<body>
<<<<<<< HEAD
    <h1>Bienvenido a Nuestro Sitio</h1>
    <p>Contenido principal mejorado</p>
=======
    <h1>Sistema de Pagos Integrado</h1>
    <p>Procesa transacciones de forma segura</p>
>>>>>>> feature/payment
</body>
</html>
```

**Los marcadores conflictivos:**
- `<<<<<<< HEAD` = Tu rama actual (main)
- `=======` = Divisor
- `>>>>>>> feature/payment` = Rama que se fusiona

### 4.5 Resolver: Opción Manual

Borra los marcadores y deja el código correcto:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Proyecto - Versión Integrada</title>
</head>
<body>
    <h1>Sistema de Pagos - Sitio Principal</h1>
    <p>Procesa transacciones de forma segura con contenido actualizado</p>
</body>
</html>
```

Luego:

```powershell
git add index.html
git commit -m "resolve: fusionar feature/payment con main (ambas versiones integradas)"
```

### 4.6 Resolver: Opción CLI (Rápida)

Si sabes que tu versión (HEAD) es correcta:

```powershell
git checkout --ours index.html
git add index.html
git commit -m "resolve: mantener versión de main"
```

O si la versión entrante es mejor:

```powershell
git checkout --theirs index.html
git add index.html
git commit -m "resolve: aceptar versión de feature/payment"
```

---

## ⏮️ PASO 5: La Máquina del Tiempo (Rebase)

El Rebase es la herramienta para limpiar tu historia local **antes de compartirla**.

### 5.1 Setup: Crear Divergencia Simple

```powershell
# Nuevo experimento
mkdir ..\lab03-rebase
cd ..\lab03-rebase
git init

git config user.name "Tu Nombre"
git config user.email "tu@email.com"

# Commit base
echo "# Proyecto Rebase Demo" > README.md
git add README.md
git commit -m "init: proyecto rebase"
```

### 5.2 Crear Rama Feature

```powershell
git switch -c feature/rebase-demo

# Commit 1 en feature
echo "Feature development - step 1" >> README.md
git add README.md
git commit -m "feat: desarrollo paso 1"

# Commit 2 en feature
echo "Feature development - step 2" >> README.md
git add README.md
git commit -m "feat: desarrollo paso 2"
```

### 5.3 Crear Cambios en Main

```powershell
git switch main

echo "Main updated" >> README.md
git add README.md
git commit -m "chore: actualizar main"
```

**Estado ANTES del Rebase:**
```
                    feature/rebase-demo ●
                                       / 
main ───●──────●───────────────────────
      init   chore
```

### 5.4 Ejecutar Rebase

```powershell
# Volver a feature
git switch feature/rebase-demo

# Rebase sobre main
git rebase main
```

**Resultado esperado:**
```
Successfully rebased and updated refs/heads/feature/rebase-demo.
```

**Estado DESPUÉS del Rebase:**
```
                              feature/rebase-demo ●
                                                 /
main ───●──────●───────────────────────────────●
      init   chore
```

✅ **¡Historial perfectamente lineal!**

### 5.5 Visualizar Cambios

```powershell
git log --oneline --graph --all
```

```
* abc5555 feat: desarrollo paso 2 (rebase)
* def4444 feat: desarrollo paso 1 (rebase)
* xyz3333 chore: actualizar main
* abc1111 init: proyecto rebase
```

### 5.6 ⚠️ LA REGLA DE ORO INQUEBRANTABLE

```
❌ NUNCA hagas rebase en ramas públicas
❌ NUNCA hagas rebase en main/master
❌ NUNCA hagas rebase en rama que otros descargaron
```

**¿Por qué?** Si alguien más descargó `feature/payment` y tú haces rebase, cambiarán los SHAs de los commits. Al hacer push, Git los verá como commits diferentes, causando **conflictos masivos y código duplicado**.

---

## 🚨 PASO 5: Auditoría, Interrupciones y Recuperación Forense

### 5.1 Git Stash: Guardar Trabajo Incompleto

**Escenario:** Estás a mitad de desarrollo en `feature/nuevo` cuando te piden un hotfix urgente en `main`.

```powershell
# Tienes cambios sin guardar
echo "WIP - trabajo incompleto" >> archivo.js

# Guarda sin hacer commit
git stash push -m "WIP: desarrollo interrumpido por hotfix"

# Verifica que está limpio
git status  # Working tree clean
```

### 5.2 Hacer Hotfix en Main

```powershell
git switch main

# Arregla el bug
echo "BUG FIX" >> hotfix.txt
git add hotfix.txt
git commit -m "hotfix: corregir error crítico"
```

### 5.3 Recuperar Trabajo Incompleto

```powershell
# Volver a tu rama
git switch feature/nuevo

# Recuperar del stash
git stash pop

# O si quieres ver qué hay en stash primero
git stash list
git stash show -p stash@{0}  # Ver contenido
git stash apply stash@{0}    # Aplicar sin eliminar
```

### 5.4 Git Restore: Deshacer Cambios Locales

```powershell
# Hiciste un cambio malo
echo "CÓDIGO MALO" >> archivo.js

# Ver daño
git diff

# Deshacer cambio
git restore archivo.js

# Verificar
cat archivo.js  # Debe estar como antes
```

### 5.5 Git RM --Cached: Eliminar Fugas de Datos

**Escenario:** Accidentalmente agregaste un archivo secreto a Git.

```powershell
# Agregaste secreto.txt sin querer
echo "AWS_KEY=xyz123" > secreto.txt
git add secreto.txt
git commit -m "whoops: agregar secreto" 😱

# Elimina del repositorio (pero lo deja en tu PC)
git rm --cached secreto.txt

# Agregalo al .gitignore
echo "secreto.txt" >> .gitignore

# Nuevo commit para limpiar
git add .gitignore
git commit -m "chore: proteger secretos en .gitignore"
```

---

## 📊 Entregables Finales de la Unidad

Para validar dominio sobre la **Arquitectura Topológica de Grafos (DAG)**, cada laboratorio requiere:

### Comando de Auditoría Visual

```powershell
git log --all --decorate --oneline --graph
```

**Resultado esperado (después de completar todo):**
```
*   m9b1234 Merge branch 'feature/payment' into main
|\
| * p8a5678 feat: agregar sistema de pagos
* | d7c9012 docs: actualizar contenido principal
|/
*   h6f3456 Merge branch 'feature/dashboard' into main
|\
| * g5e7890 feat: agregar dashboard básico
* | f4d2345 chore: agregar estilos CSS
|/
* e3c6789 feat: agregar módulo de login
* d2b1234 init: estructura base con .gitignore
```

### Evidencia a Capturar (Screenshots)

1. **`fastforward-lineal.png`**
   ```
   git log --oneline --graph --all
   ```
   Debe mostrar línea recta (sin bifurcaciones)

2. **`merge-3way-burbuja.png`**
   ```
   git log --oneline --graph --all
   ```
   Debe mostrar intersecciones "burbujas" (/)

3. **`rebase-historial-limpio.png`**
   ```
   git log --oneline --graph --all
   ```
   Debe mostrar línea lineal perfecta después de rebase

4. **`conflicto-resuelto.png`**
   - VS Code mostrando archivo con marcadores resueltos
   - Status bar mostrando "Merge (1/1)"

---

## 🎓 Resumen: 5 Pasos Dominio Total

| Paso | Concepto | Comando | Resultado |
|------|----------|---------|-----------|
| 0 | Preparación | `mkdir` + `cd` | Directorio limpio |
| 1 | .gitignore | `git init` + `.gitignore` | Protección de datos |
| 2 | Fast-Forward | `git merge` (sin divergencia) | Historial lineal |
| 3 | 3-Way Merge | `git merge` (con divergencia) | Merge commit visible |
| 4 | Conflictos | Resolver + `git add` + `git commit` | Historia integrada |
| 5 | Auditoría | `git log --graph` | DAG visualizado |

---

## 📝 Checklist de Competencia

- [ ] Entiendo qué es un `.gitignore` y por qué es crítico
- [ ] Puedo crear ramas feature sin miedo
- [ ] Distingo Fast-Forward de 3-Way Merge
- [ ] Resuelvo conflictos manualmente en VS Code
- [ ] Entiendo por qué no debo rebase ramas públicas
- [ ] Uso `git stash` para interrupciones urgentes
- [ ] Recupero archivos con `git restore`
- [ ] Visualizo el DAG con `git log --graph`

Si marcaste todos ✅, **dominas Técnicas de Fusión, Conflictos y Reintegración**.

---

**Continúa con los laboratorios detallados en archivos separados.**

Próximo: [LABORATORIO-00-FASTFORWARD.md](LABORATORIO-00-FASTFORWARD.md)
