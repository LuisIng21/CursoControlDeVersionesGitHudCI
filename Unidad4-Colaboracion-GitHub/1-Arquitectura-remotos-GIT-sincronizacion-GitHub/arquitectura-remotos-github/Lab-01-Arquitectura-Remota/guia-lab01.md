# 📡 LAB 01: Arquitectura Remota y Sincronización

**Objetivo:** Conectar un proyecto local con GitHub (push inicial)  
**Duración:** 20-25 minutos  
**Requisitos:** Git instalado, Token PAT de Lab 00

---

## 📋 Arquitectura Lab 01

```
Mi Computadora (Local)
    ↓ git init
    ↓ crear index.html
    ↓ git add + git commit
    ↓ git remote add origin
    ↓ git push -u origin main
GitHub Remoto (Origin)
```

---

## 🚀 Pasos Prácticos

### PASO 1: Crear Carpeta Local

En PowerShell o terminal:

```powershell
mkdir app-en-la-nube
cd app-en-la-nube
```

**Estado:** ✅ Carpeta creada

---

### PASO 2: Inicializar Git Localmente

```powershell
git init
git config user.name "Tu Nombre"
git config user.email "tu-email@ejemplo.com"
```

**Resultado esperado:**
```
Initialized empty Git repository in C:/.../app-en-la-nube/.git/
```

**Estado:** ✅ Repositorio Git local inicializado

---

### PASO 3: Crear Archivo HTML

En la terminal, crea `index.html`:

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
</body>
</html>
"@ | Out-File index.html
```

**Verificar:**
```powershell
cat index.html
```

**Estado:** ✅ Archivo `index.html` creado

---

### PASO 4: Hacer Primer Commit

```powershell
git add index.html
git commit -m "Initial: Create index.html with welcome message"
```

**Resultado esperado:**
```
[main (root-commit) abc1234] Initial: Create index.html with welcome message
 1 file changed, 11 insertions(+)
 create mode 100644 index.html
```

**Estado:** ✅ Primer commit realizado

---

### PASO 5: Crear Repositorio Vacío en GitHub

1. Ve a https://github.com/new
2. **Repository name:** `app-en-la-nube`
3. **Description:** "Mi primer proyecto sincronizado con GitHub"
4. **Public:** Sí (para que sea visible)
5. **IMPORTANTE:** NO marques:
   - ❌ Add a README file
   - ❌ Add .gitignore
   - ❌ Add a license
   
   (Necesitamos repo vacío para hacer push desde local)

6. Haz clic en **"Create repository"**

**Estado:** ✅ Repositorio vacío creado en GitHub

---

### PASO 6: Conectar Local con Remoto

En tu terminal, GitHub te mostrará comandos. Ejecuta:

```powershell
git remote add origin https://github.com/[TU_USERNAME]/app-en-la-nube.git
```

Reemplaza `[TU_USERNAME]` con tu username de GitHub.

**Verificar la conexión:**
```powershell
git remote -v
```

**Resultado esperado:**
```
origin  https://github.com/juanperez-dev/app-en-la-nube.git (fetch)
origin  https://github.com/juanperez-dev/app-en-la-nube.git (push)
```

**Estado:** ✅ Remoto conectado

---

### PASO 7: Hacer Push Inicial

```powershell
git push -u origin main
```

**Se te pedirá:**
- Username: Tu username GitHub
- Password: **PEGA AQUÍ EL TOKEN PAT** (no tu contraseña real)

**Resultado esperado:**
```
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100%...
remote: Resolving deltas: 100% (0/0), done.
To https://github.com/.../app-en-la-nube.git
 * [new branch]      main -> main
 * [upstream set]    main set up to track origin/main
```

**Estado:** ✅ Push exitoso a GitHub

---

### PASO 8: Verificar en GitHub

1. Ve a tu repositorio en GitHub: https://github.com/[TU_USERNAME]/app-en-la-nube
2. Deberías ver:
   - Archivo `index.html` en la raíz
   - Commit inicial visible en el historial
   - Rama `main` como predeterminada

**Estado:** ✅ Cambios visibles en GitHub

---

## 🔄 Clonar el Repositorio (Simular Otra PC)

Para demostrar que tu código está en la nube, clónalo a una nueva carpeta:

```powershell
cd ..
git clone https://github.com/[TU_USERNAME]/app-en-la-nube.git app-recuperada
cd app-recuperada
ls
cat index.html
```

**Resultado esperado:**
- Nueva carpeta `app-recuperada` creada
- Contiene `index.html` idéntico
- `.git` con historial completo

**Estado:** ✅ Repositorio clonado exitosamente

---

## 📊 Diagrama de Información Almacenada

```
app-en-la-nube (Local Original)
├── .git/
│   ├── HEAD → main
│   ├── refs/remotes/origin/main → (tracking)
│   └── objects/ (3 objetos)
├── index.html (v1)
└── .gitignore

app-recuperada (Clonado)
├── .git/ (copia del remoto)
│   ├── HEAD → main
│   ├── refs/remotes/origin/main
│   └── objects/ (3 objetos)
├── index.html (v1 - idéntico)
└── .gitignore
```

---

## 📸 Entregable

**Archivo a capturar:** `RemotosYClonacion_TuNombre_TuApellido.png`

Abre VS Code mostrando:
1. Carpeta `app-recuperada` abierta
2. Archivo `index.html` visible y seleccionado
3. El contenido del archivo en el editor
4. Título de la ventana mostrando "app-recuperada"

O desde terminal:
```powershell
cd app-recuperada
ls -la
cat index.html
```

**Lo que debe verse:**
```
carpeta: app-recuperada
archivos: .git/, index.html, .gitignore
contenido: <html> tag visible
```

---

## 🔑 Comandos Clave de Lab 01

| Comando | Propósito |
|---------|-----------|
| `git init` | Inicializar repo local |
| `git add <archivo>` | Preparar cambios |
| `git commit -m "msg"` | Guardar cambios localmente |
| `git remote add origin <URL>` | Conectar con GitHub |
| `git push -u origin main` | Enviar código a GitHub |
| `git clone <URL>` | Descargar repositorio |
| `git remote -v` | Ver remotes configurados |

---

## 💡 Conceptos Clave

### Remote
Un remoto es una **URL** que apunta a GitHub:
```bash
origin = https://github.com/usuario/repo.git
```

### Origin
Nombre predeterminado del repositorio principal:
```bash
git push origin main  # Envía a "origin"
```

### Push
Envía código local a GitHub:
```bash
git push -u origin main
# -u: set upstream (tracking)
# origin: remoto a usar
# main: rama a enviar
```

### Clone
Descarga un repositorio completo desde GitHub:
```bash
git clone <URL>  # Descarga TODO
```

---

## ✅ Validación Final

- [ ] Carpeta local `app-en-la-nube` creada
- [ ] Git inicializado (`git init`)
- [ ] Archivo `index.html` creado
- [ ] Primer commit realizado
- [ ] Repositorio en GitHub creado (vacío)
- [ ] Remoto conectado (`git remote add origin`)
- [ ] Push exitoso (`git push -u origin main`)
- [ ] Código visible en GitHub
- [ ] Clonación exitosa en `app-recuperada`
- [ ] Screenshot capturado

---

## 🚀 Información Para Próximos Labs

Guarda para Lab 02:
```
Repositorio Local:  C:/ruta/app-en-la-nube
Repositorio Clonado: C:/ruta/app-recuperada
URL GitHub:         https://github.com/[usuario]/app-en-la-nube.git
Rama Principal:     main
```

---

**Lab 01 completado.** ✅

Continúa con [Lab 02: Flujo Diario y Branching](../Lab-02-Flujo-Diario-Branching/guia-lab02.md)
