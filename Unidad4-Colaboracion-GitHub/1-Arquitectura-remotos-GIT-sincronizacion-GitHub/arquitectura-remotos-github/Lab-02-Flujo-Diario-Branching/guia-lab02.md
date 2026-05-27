# 🔄 LAB 02: Flujo Diario y Branching

**Objetivo:** Dominar el flujo diario: fetch, pull, branching, push feature branches  
**Duración:** 25-30 minutos  
**Requisitos:** Lab 01 completado

---

## 📋 Arquitectura Lab 02

```
GitHub (Remote - Sin cambios locales)
    ↓ (Simulamos cambios de compañero)
    ↓ Editar index.html en GitHub
    ↓
Mi Computadora (Local) - app-en-la-nube
    ↓ git fetch origin
    ↓ git pull origin main
    ↓ (ahora tenemos cambios remotos)
    ↓ git switch -c feat/aporte-local
    ↓ crear rama feature
    ↓ editar index.html
    ↓ git commit
    ↓ git push -u origin feat/aporte-local
    ↓
GitHub (Remote)
    ├── main (con cambios remotos)
    └── feat/aporte-local (nueva rama con nuestros cambios)
```

---

## 🚀 Pasos Prácticos

### PASO 1: Simular Cambios en GitHub (Compañero)

1. Ve a https://github.com/[TU_USERNAME]/app-en-la-nube
2. Haz clic en el archivo `index.html`
3. Haz clic en el **lápiz** (Edit)
4. Reemplaza el contenido con:

```html
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi Primer Proyecto en GitHub</title>
</head>
<body>
    <h1>¡Bienvenido a mi primer proyecto en GitHub!</h1>
    <p>Este proyecto demuestra la sincronización entre local y remoto.</p>
    <p>Creado: 26/05/2026</p>
    <hr>
    <p><strong>Actualizado desde GitHub:</strong> Ahora tenemos colaboración!</p>
</body>
</html>
```

5. En la parte inferior, haz clic en **"Commit changes"**
6. Mensaje: "Update index.html with collaboration message"
7. Confirma

**Estado:** ✅ Cambios guardados en GitHub (main)

---

### PASO 2: Sincronizar Local con Fetch

En PowerShell, en tu carpeta `app-en-la-nube`:

```powershell
git fetch origin
```

**Resultado esperado:**
```
remote: Counting objects: 3, done.
remote: Compressing objects: 100% (2/2), done.
remote: Total 3 (delta 1), reused 3 (delta 1), pack-reused 0
Unpacking objects: 100% (3/3), done.
From https://github.com/.../app-en-la-nube
   abc1234..def5678  main       -> origin/main
```

**¿Qué pasó?**
- Git **descargó** cambios remotos
- Tu rama local `main` **NO cambió** aún
- Los cambios están en `origin/main` (rama de tracking)

**Verificar:**
```powershell
cat index.html
```

**Resultado:** El archivo local **AÚN tiene la versión vieja** (sin cambios)

**Estado:** ✅ Cambios descargados en origin/main

---

### PASO 3: Aplicar Cambios con Pull

Ahora sí aplicamos los cambios:

```powershell
git pull origin main
```

**Resultado esperado:**
```
Updating abc1234..def5678
Fast-forward
 index.html | 2 +
 1 file changed, 1 insertion(+)
```

**Verificar:**
```powershell
cat index.html
```

**Resultado:** El archivo local **AHORA tiene la versión nueva**

**Estado:** ✅ Cambios aplicados localmente

---

### PASO 4: Crear Rama Feature

Ahora trabajaremos en rama separada:

```powershell
git switch -c feat/aporte-local
```

Alternativas (hacen lo mismo):
```powershell
git checkout -b feat/aporte-local
git branch feat/aporte-local && git switch feat/aporte-local
```

**Verificar rama actual:**
```powershell
git branch -v
```

**Resultado esperado:**
```
  main              def5678 Update index.html with collaboration message
* feat/aporte-local def5678 Update index.html with collaboration message
```

(El asterisco `*` indica rama activa)

**Estado:** ✅ Rama feature creada y activa

---

### PASO 5: Realizar Cambios en la Rama Feature

Edita `index.html` agregando más contenido:

```powershell
@"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Mi Primer Proyecto en GitHub</title>
</head>
<body>
    <h1>¡Bienvenido a mi primer proyecto en GitHub!</h1>
    <p>Este proyecto demuestra la sincronización entre local y remoto.</p>
    <p>Creado: 26/05/2026</p>
    <hr>
    <p><strong>Actualizado desde GitHub:</strong> Ahora tenemos colaboración!</p>
    <hr>
    <h2>Mi Aporte Local</h2>
    <p>Estoy agregando esta sección desde mi rama feature <strong>feat/aporte-local</strong></p>
    <p>Esta será mi contribución especial a este proyecto.</p>
    <ul>
        <li>Punto 1</li>
        <li>Punto 2</li>
        <li>Punto 3</li>
    </ul>
"@ | Out-File index.html
```

**Verificar:**
```powershell
cat index.html
```

**Estado:** ✅ Cambios realizados en rama feature

---

### PASO 6: Commit en la Rama Feature

```powershell
git add index.html
git commit -m "feat: Add personal contribution section to index.html"
```

**Resultado esperado:**
```
[feat/aporte-local abc9999] feat: Add personal contribution section to index.html
 1 file changed, 10 insertions(+)
```

**Verificar estado:**
```powershell
git log --oneline
```

**Resultado:**
```
abc9999 feat: Add personal contribution section to index.html
def5678 Update index.html with collaboration message
abc1234 Initial: Create index.html with welcome message
```

**Estado:** ✅ Commit realizado en rama feature

---

### PASO 7: Push de la Rama Feature

```powershell
git push -u origin feat/aporte-local
```

**Resultado esperado:**
```
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Writing objects: 100%...
remote: Resolving deltas: 100% (1/1), done.
remote:
remote: Create a pull request for 'feat/aporte-local' on GitHub by visiting:
remote:      https://github.com/.../pull/new/feat/aporte-local
...
To https://github.com/.../app-en-la-nube.git
 * [new branch]      feat/aporte-local -> feat/aporte-local
 * [upstream set]    feat/aporte-local set up to track origin/feat/aporte-local
```

**Estado:** ✅ Rama feature enviada a GitHub

---

### PASO 8: Verificar en GitHub

1. Ve a https://github.com/[TU_USERNAME]/app-en-la-nube
2. Verás:
   - Selector de ramas (por defecto muestra "main")
   - Haz clic en el selector
   - Verás dos ramas:
     - `main` (con cambios del paso 1)
     - `feat/aporte-local` (tu nueva rama)
3. Selecciona `feat/aporte-local`
4. Verás `index.html` con todos tus cambios

**Estado:** ✅ Rama feature visible en GitHub

---

## 📊 Comparación: main vs feat/aporte-local

**En GitHub:**

```
main branch:
- Cambios de compañero (actualización)
- index.html con: "Ahora tenemos colaboración!"

feat/aporte-local branch:
- Tu rama feature (independiente)
- index.html con: "Ahora tenemos colaboración!" + tu aporte
- Incluye: "Mi Aporte Local" sección
```

---

## 🔑 Conceptos Clave de Lab 02

### Fetch vs Pull

| Comando | Acción | Cuándo |
|---------|--------|--------|
| `git fetch` | Descarga sin aplicar | Para inspeccionar primero |
| `git pull` | Descarga y aplica | Cuando confías en cambios |

### Switch vs Checkout

| Comando | Propósito |
|---------|-----------|
| `git switch -c nombre` | Crear Y cambiar a nueva rama |
| `git switch nombre` | Solo cambiar a rama existente |
| `git checkout -b nombre` | Alternativa vieja (switch es más claro) |

### Ramas Feature

Una rama feature es:
- **Independiente** de main
- **Aislada** de cambios de otros
- **Fusionable** cuando esté lista
- **Nombrada** con patrón: `feat/descripcion`

```
main ────────────────────────
      \                      ↓
       feat/aporte-local─────→ ↓
                        (merge aquí)
```

---

## 📈 Estado Git Después de Lab 02

```
Tu Repositorio Local (app-en-la-nube):
├── main (tracking origin/main)
│   └── Último commit: "Update index.html with collaboration message"
│
└── feat/aporte-local (tracking origin/feat/aporte-local) ← RAMA ACTUAL
    └── Último commit: "feat: Add personal contribution section"

GitHub Remoto:
├── main
│   └── Commit de compañero
│
└── feat/aporte-local
    └── Tu commit con cambios
```

---

## 🔄 Visualizar Todas las Ramas

```powershell
# Ramas locales
git branch

# Ramas remotas
git branch -r

# Todas
git branch -a
```

**Resultado esperado:**
```
  main
* feat/aporte-local
  remotes/origin/main
  remotes/origin/feat/aporte-local
```

---

## 📸 Entregable

**Archivo a capturar:** `FlujoDiario_TuNombre_TuApellido.png`

Abre VS Code mostrando:
1. Carpeta `app-en-la-nube` abierta
2. Archivo `index.html` visible
3. **LO MÁS IMPORTANTE:** Esquina inferior-izquierda mostrando rama `feat/aporte-local`

**Ejemplo de lo que debe verse:**
```
VS Code
├── Explorer (carpeta app-en-la-nube)
├── Editor (index.html abierto)
└── Status Bar (abajo)
    └── "feat/aporte-local" visible
```

---

## 🎯 Validación Final

- [ ] Cambios editados en GitHub
- [ ] `git fetch origin` ejecutado
- [ ] `git pull origin main` aplicado
- [ ] Rama feature creada: `git switch -c feat/aporte-local`
- [ ] Cambios realizados localmente
- [ ] Commit en rama feature: `git commit`
- [ ] Push a rama feature: `git push -u origin feat/aporte-local`
- [ ] Rama visible en GitHub
- [ ] VS Code muestra rama activa (feat/aporte-local)
- [ ] Screenshot capturado

---

## 💡 Flujo Diario Real

Después de Lab 02, tu flujo diario será:

```powershell
# Mañana
git fetch origin              # ¿Cambios remotos?
git pull origin main          # Sincronizar si hay cambios

# Trabajo
git switch -c feat/nuevo      # Crear rama para nueva tarea
# ... editar archivos ...
git add .
git commit -m "feat: descripción"

# Subir mi trabajo
git push -u origin feat/nuevo

# En GitHub
# → Crear Pull Request
# → Code review
# → Merge a main
```

---

**Lab 02 completado.** ✅

Continúa con [Lab 03: Proyecto Integrador Completo](../Lab-03-Integrador-Completo/guia-lab03.md)
