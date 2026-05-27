# 💥 LABORATORIO 02: Resolución de Conflictos

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Laboratorio:** 02  
**Duración:** 25-30 minutos  
**Nivel:** Intermedio  
**Prerequisito:** Lab 01, comprender 3-Way Merge

---

## 🎯 Objetivo

Crear conflictos intencionales, entender los marcadores de conflicto y resolver de forma manual.

---

## 📋 Pasos de Ejecución

### PASO 1: Crear Proyecto y Divergencia de Conflicto

```powershell
cd "C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion\laboratorios-practicos"

mkdir lab02-conflictos
cd lab02-conflictos

git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"

# Crear archivo inicial que AMBAS ramas modificarán
@"
# Configuración de Aplicación

## Puerto de Servidor
PORT = 3000

## Base de Datos
DATABASE_URL = localhost:5432

## Entorno
ENVIRONMENT = development
"@ | Out-File config.txt

git add config.txt
git commit -m "init: agregar configuración inicial"
```

### PASO 2: Crear Rama de Producción

```powershell
git switch -c feature/production-config

# MODIFICAR LA MISMA LÍNEA (conflicto garantizado)
@"
# Configuración de Aplicación

## Puerto de Servidor
PORT = 8080

## Base de Datos
DATABASE_URL = prod.db.server:5432

## Entorno
ENVIRONMENT = production
"@ | Out-File config.txt

git add config.txt
git commit -m "config: configurar para producción"
```

### PASO 3: Modificar Mismos Datos en Main

```powershell
git switch main

# MODIFICAR EXACTAMENTE LAS MISMAS LÍNEAS (conflicto)
@"
# Configuración de Aplicación

## Puerto de Servidor
PORT = 4000

## Base de Datos
DATABASE_URL = dev.local:5432

## Entorno
ENVIRONMENT = development
"@ | Out-File config.txt

git add config.txt
git commit -m "config: ajustar puerto a 4000 para desarrollo"
```

### PASO 4: Intentar Merge (¡CONFLICTO!)

```powershell
git merge feature/production-config
```

**Resultado esperado (CONFLICTO):**
```
Auto-merging config.txt
CONFLICT (content): Merge conflict in config.txt
Automatic merge failed; fix conflicts and then commit the result.
```

### PASO 5: Examinar Archivo Conflictivo

```powershell
cat config.txt
```

**Contenido con marcadores de conflicto:**
```
# Configuración de Aplicación

## Puerto de Servidor
<<<<<<< HEAD
PORT = 4000
=======
PORT = 8080
>>>>>>> feature/production-config

## Base de Datos
<<<<<<< HEAD
DATABASE_URL = dev.local:5432
=======
DATABASE_URL = prod.db.server:5432
>>>>>>> feature/production-config

## Entorno
ENVIRONMENT = development
```

### PASO 6: Entender los Marcadores

```
<<<<<<< HEAD
     ↑ Comienza sección de conflicto
     Esta es TU versión (rama actual = HEAD = main)

PORT = 4000
     ↓

=======
     ↑ Divisor

PORT = 8080
     ↓ 
>>>>>>> feature/production-config
     ↑ Fin de conflicto
     Esta es la versión de la rama que se fusiona
```

### PASO 7: Resolver Manual (Decisión Consciente)

Opción A: Mantener ambas versiones

```powershell
@"
# Configuración de Aplicación

## Puerto de Servidor
PORT = 4000  # Desarrollo local
PROD_PORT = 8080  # Producción

## Base de Datos
DATABASE_URL = dev.local:5432  # Desarrollo
PROD_DATABASE_URL = prod.db.server:5432  # Producción

## Entorno
ENVIRONMENT = development
"@ | Out-File config.txt
```

Opción B: Elegir versión manual

```powershell
@"
# Configuración de Aplicación - INTEGRADA

## Puerto de Servidor
# Usar puerto 3000 como compromiso entre 4000 y 8080
PORT = 3000

## Base de Datos
DATABASE_URL = dev.local:5432

## Entorno
ENVIRONMENT = development
"@ | Out-File config.txt
```

Opción C: Usar CLI rápida

```powershell
# Mantener nuestra versión (HEAD)
git checkout --ours config.txt

# O mantener la versión entrante
git checkout --theirs config.txt
```

### PASO 8: Marcar Conflicto como Resuelto

```powershell
# Ver estado
git status

# Debe mostrar:
# Unmerged paths:
#   both modified:   config.txt

# Agregar archivo resuelto
git add config.txt
```

### PASO 9: Completar Merge

```powershell
git commit -m "resolve: integrar configuración de producción con desarrollo"
```

**Resultado esperado:**
```
[main abc9999] resolve: integrar configuración de producción con desarrollo
```

### PASO 10: Visualizar DAG Completo

```powershell
git log --all --oneline --graph
```

**Resultado:**
```
*   abc9999 (HEAD -> main) resolve: integrar configuración
|\
| * def8888 config: configurar para producción
* | xyz7777 config: ajustar puerto a 4000
|/
* rst6666 init: agregar configuración inicial
```

---

## 🔍 Conflicto en VS Code (Visual)

Si tienes VS Code abierto:

```powershell
code config.txt
```

VS Code mostrará botones coloridos:
- **Accept Current Change** (azul) = tu versión (HEAD)
- **Accept Incoming Change** (verde) = versión entrante
- **Accept Both Changes** (naranja) = mantener ambas
- **Compare** (gris) = ver diferencias lado a lado

---

## 🆘 Conflicto Durante Rebase (Diferente)

Si la siguiente clase es rebase y ocurre conflicto:

```powershell
# Ver estado
git status

# Arreglar el archivo
code archivo.txt

# NO hacer commit nuevamente
git add archivo.txt

# Usar comando especial
git rebase --continue

# Si necesitas cancelar
git rebase --abort
```

---

## 📸 Entregable

**Captura de pantalla requerida:** `lab02-conflicto-resuelto.png`

Mostrar:
1. VS Code con archivo conflictivo
2. Botones "Accept..." visibles
3. O terminal con `git status` y `git log --graph`

---

## 💡 Conceptos Clave

### Conflicto Ocurre Cuando
- Dos ramas modifican **el mismo archivo**
- En **las mismas líneas**
- Git no puede decidir automáticamente

### Marcadores Conflictivos
```
<<<<<<< HEAD            ← Comienza conflicto
Tu versión aquí
=======               ← Divisor
Versión entrante aquí
>>>>>>> rama_nombre   ← Fin conflicto
```

### Resolución es Decisión Humana
Git simplemente marca; **TÚ** decides qué código sobrevive.

### Tipos de Resolución
1. **Mantener ours** (`git checkout --ours`)
2. **Mantener theirs** (`git checkout --theirs`)
3. **Editar manual** (combinar ambas)
4. **Mantener ambas** (variables duplicadas)

---

## ⏭️ Siguiente Laboratorio

**[LABORATORIO-03-REBASE.md](LABORATORIO-03-REBASE.md)**

En el próximo lab aprenderás a **limpiar historiales con rebase** (solo en ramas locales).

---

**Lab 02 Completado.** ✅
