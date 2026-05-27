# ⏮️ LABORATORIO 03: Rebase (La Máquina del Tiempo)

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Laboratorio:** 03  
**Duración:** 25-30 minutos  
**Nivel:** Avanzado  
**Prerequisito:** Lab 02, comprender conflictos

---

## 🎯 Objetivo

Dominar **rebase** para limpiar historiales **locales** y mantener una línea temporal lineal.

⚠️ **REGLA DE ORO:** Nunca rebase en ramas públicas que otros descargaron.

---

## 📋 Pasos de Ejecución

### PASO 1: Crear Proyecto Base

```powershell
cd "C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion\laboratorios-practicos"

mkdir lab03-rebase
cd lab03-rebase

git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"

# Archivo inicial
@"
# Proyecto Rebase Demo
Proyecto para demostrar limpieza de historial.
"@ | Out-File README.md

git add README.md
git commit -m "init: proyecto rebase"
```

### PASO 2: Crear Rama Feature

```powershell
git switch -c feature/rebase-demo

# Commit 1
@"
# Proyecto Rebase Demo
Proyecto para demostrar limpieza de historial.

## Feature Branch Demo
Desarrollo local de nuevas características.
"@ | Out-File README.md

git add README.md
git commit -m "feat: agregar descripción de feature branch"

# Commit 2
@"
# Proyecto Rebase Demo
Proyecto para demostrar limpieza de historial.

## Feature Branch Demo
Desarrollo local de nuevas características.

### Paso 1
Explicación paso 1 del feature.
"@ | Out-File README.md

git add README.md
git commit -m "docs: agregar paso 1 de documentación"

# Commit 3
@"
# Proyecto Rebase Demo
Proyecto para demostrar limpieza de historial.

## Feature Branch Demo
Desarrollo local de nuevas características.

### Paso 1
Explicación paso 1 del feature.

### Paso 2
Explicación paso 2 del feature.
"@ | Out-File README.md

git add README.md
git commit -m "docs: agregar paso 2 de documentación"
```

### PASO 3: Simular Cambios en Main

```powershell
git switch main

# Cambio en main
@"
# Proyecto Rebase Demo
Proyecto para demostrar limpieza de historial.

## Actualizaciones de Main
El equipo principal ha hecho cambios.
"@ | Out-File README.md

git add README.md
git commit -m "chore: actualizar main con cambios del equipo"
```

**Estado ANTES del Rebase:**
```
feature/rebase-demo ────●──────●──────●
                                      /
main ────●──────●───────────────────────
        /       /
      init    chore
```

### PASO 4: Ver Historial Divergente

```powershell
git log --all --oneline --graph
```

**Resultado:**
```
* abc1111 docs: agregar paso 2 de documentación
* def2222 docs: agregar paso 1 de documentación
* xyz3333 feat: agregar descripción de feature branch
| * uvw4444 chore: actualizar main con cambios del equipo
|/
* rst5555 init: proyecto rebase
```

### PASO 5: Cambiar a Feature y Hacer Rebase

```powershell
# Cambiar a rama feature
git switch feature/rebase-demo

# Ver ubicación
git branch
# Debe mostrar * feature/rebase-demo

# EJECUTAR REBASE
git rebase main
```

**Resultado esperado:**
```
Successfully rebased and updated refs/heads/feature/rebase-demo.
```

### PASO 6: Visualizar Historial DESPUÉS del Rebase

```powershell
git log --all --oneline --graph
```

**Resultado (historial lineal perfecto):**
```
* abc2222 docs: agregar paso 2 de documentación
* def3333 docs: agregar paso 1 de documentación
* xyz4444 feat: agregar descripción de feature branch
* uvw5555 chore: actualizar main con cambios del equipo
* rst6666 init: proyecto rebase
```

✅ **¡Línea recta perfecta! Sin bifurcaciones.**

### PASO 7: Entender Lo Que Pasó

**Conceptualmente:**

1. Git **pausó** tus 3 commits
2. Git **actualizó la base** a `main` (nuevo commit chore)
3. Git **re-aplicó** tus 3 commits uno por uno en la punta

**Visualmente:**
```
ANTES:
feature ────●──────●──────●
             /    ↑ Tu trabajo
            /    (3 commits)
main ───────●─────────────

DESPUÉS:
feature ────────────────────●──────●──────●
                            /    ↑ Tu trabajo re-aplicado
                           /    (mismos cambios, nuevo SHA)
main ───────────────────────●
                       Nueva base
```

### PASO 8: Verificar SHAs Cambiados

```powershell
# Los SHAs de tus commits CAMBIARON
# Esto es normal y esperado

git log --oneline | head -5
```

Los SHAs serán diferentes porque se recalcuaron con la nueva base.

### PASO 9: Ahora Mergear es Fast-Forward

```powershell
# Volver a main
git switch main

# Mergear es ahora Fast-Forward (porque main está en la base)
git merge feature/rebase-demo
```

**Resultado:**
```
Updating uvw5555..abc2222
Fast-forward
 README.md | 10 ++++++++++
```

### PASO 10: Verificar Historial Final

```powershell
git log --oneline --graph
```

**Resultado:**
```
* abc2222 (HEAD -> main, feature/rebase-demo) docs: agregar paso 2
* def3333 docs: agregar paso 1
* xyz4444 feat: agregar descripción de feature branch
* uvw5555 chore: actualizar main con cambios del equipo
* rst6666 init: proyecto rebase
```

✅ **Historial limpio, sin merge commits innecesarios.**

---

## ⚠️ Conflictos Durante Rebase

Si ocurre conflicto durante rebase:

```powershell
# Git pausará el rebase
git status

# Ver conflicto
cat archivo.conflictivo

# Resolver manualmente
code archivo.conflictivo

# Después de resolver:
git add archivo.conflictivo

# NO hacer commit; usar:
git rebase --continue

# Si necesitas cancelar todo:
git rebase --abort
```

---

## 🚨 Cuándo NO Usar Rebase

```
❌ NUNCA rebase en rama pública (main, master, develop)
❌ NUNCA rebase si otros descargaron la rama
❌ NUNCA rebase con --force en repositorio compartido
```

**¿Por qué?** Si alguien descargó `feature/payment` y tú haces rebase, cambiarán los SHAs. Al hacer push, Git verá ambos historiales como diferentes, causando caos de merges automáticos y código duplicado.

### Buen Uso de Rebase

```
✅ Limpiar rama local ANTES de hacer push
✅ Rebase en ramas que SOLO TÚ usas
✅ Rebase antes de crear Pull Request
✅ Rebase en ramas feature que nadie más ha descargado
```

---

## 📊 Comparación: Merge vs Rebase

| Aspecto | Merge | Rebase |
|---------|-------|--------|
| Historial | Preserva todo | Limpia/Reescribe |
| DAG | Con bifurcaciones | Lineal |
| Merge Commits | ✅ Sí | ❌ No |
| Público | ✅ Seguro | ❌ Peligroso |
| Cuándo | Integración final | Limpieza local |
| Reversible | ✅ Sí | ⚠️ Difícil |

---

## 📸 Entregable

**Captura de pantalla requerida:** `lab03-rebase-historial-limpio.png`

```powershell
git log --all --oneline --graph
```

**Lo que debe verse:**
```
Línea perfectamente recta:
* abc2222 (HEAD -> main) docs: agregar paso 2
* def3333 docs: agregar paso 1
* xyz4444 feat: agregar descripción
* uvw5555 chore: actualizar main
* rst6666 init: proyecto rebase
```

---

## 💡 Conceptos Clave

### Rebase = "Re-base"
Cambiar la "base" (punto de inicio) de tus commits.

### Pausa y Re-aplica
Git pausa tus commits, actualiza base, vuelve a aplicar.

### SHAs Cambian
Es normal y esperado. Los commits se recalculan.

### Regla de Oro Inquebrantable
**Nunca hagas rebase en ramas públicas.**

---

## ⏭️ Siguiente Laboratorio

**[LABORATORIO-04-STASH-RESTORE.md](LABORATORIO-04-STASH-RESTORE.md)**

En el próximo lab aprenderás **git stash** (guardar trabajo) y **git restore** (deshacer cambios).

---

**Lab 03 Completado.** ✅
