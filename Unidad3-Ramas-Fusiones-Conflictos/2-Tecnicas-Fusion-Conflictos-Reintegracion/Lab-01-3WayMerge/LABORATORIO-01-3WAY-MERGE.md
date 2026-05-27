# 🔀 LABORATORIO 01: 3-Way Merge (Fusión con Divergencia)

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Laboratorio:** 01  
**Duración:** 20-25 minutos  
**Nivel:** Intermedio  
**Prerequisito:** Lab 00 completado, GUIA-TECNICAS-FUSION.md - Paso 3

---

## 🎯 Objetivo

Aprender cuándo y por qué Git crea un **Merge Commit** cuando los historiales divergen.

**Concepto Visual:**
```
                  feature/dashboard ●
                                   /
main ───●──────●───────────────────●  ← Merge Commit
       /         /                 │
     init     style.css       (integración)

       (divergencia)
```

---

## 📋 Pasos de Ejecución

### PASO 1: Crear Nuevo Proyecto

```powershell
cd "C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion\laboratorios-practicos"

mkdir lab01-3way-merge
cd lab01-3way-merge

git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"
```

### PASO 2: Estructura Inicial

```powershell
@"
<!DOCTYPE html>
<html>
<head>
    <title>Aplicación</title>
</head>
<body>
    <h1>Bienvenido</h1>
</body>
</html>
"@ | Out-File index.html

@"
# Lab 01: 3-Way Merge Demo
Demostración de fusión con divergencia.
"@ | Out-File README.md

git add .
git commit -m "init: estructura base"
```

### PASO 3: Crear Primera Rama Feature

```powershell
# Crear rama dashboard
git switch -c feature/dashboard

# Crear dashboard.html
@"
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard</title>
</head>
<body>
    <h1>Panel de Control</h1>
    <div class="stats">
        <p>Usuarios activos: 150</p>
        <p>Ingresos: $5,200</p>
    </div>
</body>
</html>
"@ | Out-File dashboard.html

git add dashboard.html
git commit -m "feat: agregar dashboard"

# Segundo commit en feature
@"
<!DOCTYPE html>
<html>
<head>
    <title>Dashboard</title>
    <style>
        .stats { border: 1px solid #ccc; padding: 10px; }
        .stats p { margin: 5px 0; }
    </style>
</head>
<body>
    <h1>Panel de Control</h1>
    <div class="stats">
        <p>Usuarios activos: 150</p>
        <p>Ingresos: $5,200</p>
        <p>Conversión: 12.5%</p>
    </div>
</body>
</html>
"@ | Out-File dashboard.html

git add dashboard.html
git commit -m "style: mejorar dashboard con CSS"
```

**Estado actual:**
```
feature/dashboard ───●──────●
                            │
                      (2 commits)

main ─────●
       init
```

### PASO 4: Simular Cambios Paralelos en Main

```powershell
# Volver a main
git switch main

# Simular trabajo de otro desarrollador
@"
* {
    margin: 0;
    padding: 0;
    font-family: Arial, sans-serif;
}

body {
    background-color: #f5f5f5;
    color: #333;
}

h1 {
    color: #007bff;
}
"@ | Out-File style.css

git add style.css
git commit -m "chore: agregar estilos globales"

# Otro cambio en main
@"
<!DOCTYPE html>
<html>
<head>
    <title>Aplicación Mejorada</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <h1>Bienvenido - Versión 2</h1>
    <p>Nueva interfaz disponible</p>
</body>
</html>
"@ | Out-File index.html

git add index.html
git commit -m "docs: actualizar página principal"
```

**Estado AHORA (DIVERGENCIA):**
```
                feature/dashboard ───●──────●
                                            /
main ─────●──────●──────●───────────────────
         /        │      └─ docs: actualizar
         init     └─ chore: agregar estilos
```

### PASO 5: Visualizar Divergencia

```powershell
git log --all --oneline --graph
```

**Resultado esperado:**
```
* abc1111 style: mejorar dashboard con CSS
* def2222 feat: agregar dashboard
| * xyz3333 docs: actualizar página principal
| * uvw4444 chore: agregar estilos globales
|/
* rst5555 init: estructura base
```

✅ **La "barra" (|) y la "barra diagonal" (/) indican divergencia.**

### PASO 6: FUSIONAR (3-Way Merge)

```powershell
# Asegurate de estar en main
git branch

# Ejecutar merge
git merge feature/dashboard
```

**Resultado esperado (sin conflicto, porque no editamos los mismos archivos):**
```
Merge made by the 'ort' strategy.
 dashboard.html | 15 ++++++++++++
 1 file changed, 1 insertion(+)
```

### PASO 7: Verificar Merge Commit

```powershell
# Ver el nuevo commit
git log --oneline

# Busca el merge commit
```

**Resultado:**
```
abc6666 Merge branch 'feature/dashboard' into main
abc1111 style: mejorar dashboard con CSS
def2222 feat: agregar dashboard
xyz3333 docs: actualizar página principal
uvw4444 chore: agregar estilos globales
rst5555 init: estructura base
```

### PASO 8: Visualizar DAG Completo

```powershell
git log --all --decorate --oneline --graph
```

**Resultado esperado (intersección/burbuja):**
```
*   abc6666 (HEAD -> main) Merge branch 'feature/dashboard' into main
|\
| * abc1111 style: mejorar dashboard con CSS
| * def2222 feat: agregar dashboard
* | xyz3333 docs: actualizar página principal
* | uvw4444 chore: agregar estilos globales
|/
* rst5555 init: estructura base
```

✅ **La intersección (|\) indica 3-Way Merge.**

### PASO 9: Entender el Merge Commit

```powershell
# Ver detalles del merge commit
git log -1 --format=fuller

# Ver los padres del merge
git cat-file -p abc6666
```

Verás algo como:
```
commit abc6666...
Merge: xyz3333 abc1111
Author: Tu Nombre <tu@email.com>
Date: ...

    Merge branch 'feature/dashboard' into main
```

**El "Merge: xyz3333 abc1111" significa:**
- xyz3333 = último commit de main
- abc1111 = último commit de feature/dashboard
- Git combinó ambos automáticamente

### PASO 10: Archivos Finales

```powershell
ls
```

**Resultado:**
```
dashboard.html (de feature)
index.html (de main, actualizado)
style.css (de main)
README.md
```

---

## 🔍 Diferencia: Fast-Forward vs 3-Way Merge

| Aspecto | Fast-Forward | 3-Way Merge |
|---------|--------------|------------|
| Divergencia | ❌ No | ✅ Sí |
| Merge Commit | ❌ No | ✅ Sí |
| DAG | Lineal | Burbuja (|\) |
| Comando | `git merge branch` | `git merge branch` |
| Cuándo | Feature sin cambios en main | Feature con cambios en main |

---

## 📸 Entregable

**Captura de pantalla requerida:** `lab01-3way-merge-dag.png`

```powershell
git log --all --decorate --oneline --graph
```

**Lo que debe verse:**
```
*   Merge branch 'feature/dashboard' into main  ← Intersección
|\
| * Commits de feature/dashboard
* | Commits de main
|/
* Commit base
```

---

## 💡 Conceptos Clave

### 3-Way Merge
Cuando Git fusiona dos historiales divergentes, crea un **commit de fusión** que tiene dos padres.

### Merge Commit Automático
Git abrirá un editor (Vim) para confirmar el merge. En PowerShell Windows, simplemente presiona Enter si está bien.

### Por Qué Se Necesita Merge Commit
Porque es un "punto de integración" que marca dónde se unieron dos ramas.

### No Es Más Complicado
Aunque hay un commit extra, la fusión es **automática** si no hay conflictos en el mismo archivo.

---

## ⏭️ Siguiente Laboratorio

Completa este lab y sigue con:
**[LABORATORIO-02-CONFLICTOS.md](LABORATORIO-02-CONFLICTOS.md)**

En el próximo lab crearemos **conflictos reales** para aprender a resolverlos.

---

**Lab 01 Completado.** ✅
