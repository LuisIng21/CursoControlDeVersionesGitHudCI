# 🎯 LAB 03: Proyecto Integrador Completo

**Objetivo:** Ciclo de vida completo: init → push → sincronización → branching → clonación multi-PC  
**Duración:** 40-50 minutos  
**Requisitos:** Lab 01 y Lab 02 completados

---

## 📋 Arquitectura Lab 03

```
FASE 1: Nacimiento Local
┌──────────────────────┐
│ lab03-integrador/    │
│ ├── git init         │
│ ├── index.html       │
│ └── commit 1         │
└──────────┬───────────┘
           │
           ↓ git push -u origin main
┌──────────────────────────────────┐
│ GitHub                           │
│ ├── main (index.html)            │
└──────────┬──────────────────────┘
           │
FASE 2: Cambios Remotos (Compañero)
│         │
│         ├── Agrega estilos.css
│         ↓
FASE 3: Sincronización Local
│         │
├─────────┘ git fetch + pull
│         │ index.html actualizado
│         ↓
        Ahora tenemos estilos.css localmente
FASE 4: Rama Feature
│         │
├─────────┘ git switch -c feat/logica-js
│         │ Crear app.js
│         ├── git commit
│         ↓ git push -u origin feat/logica-js
GitHub │ (rama feature)
│         │
│         ↓
FASE 5: Clonación Multi-PC
│         │
└─────────┘ git clone → pc-oficina/
          (simula otra computadora)
```

---

## 🚀 Pasos Prácticos

### PASO 1: Crear Proyecto en Carpeta Local

En PowerShell, cambia al directorio maestro y crea carpeta:

```powershell
# Si estás en app-en-la-nube, retrocede
cd ..
# O navega manualmente a arquitectura-remotos-github/

mkdir lab03-integrador
cd lab03-integrador
```

**Estado:** ✅ Carpeta `lab03-integrador` creada

---

### PASO 2: Inicializar Git Localmente

```powershell
git init
git config user.name "Tu Nombre"
git config user.email "tu-email@ejemplo.com"
```

**Resultado esperado:**
```
Initialized empty Git repository in .../lab03-integrador/.git/
```

**Estado:** ✅ Git inicializado

---

### PASO 3: Crear index.html Inicial

```powershell
@"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Proyecto Integrador - Lab 03</title>
</head>
<body>
    <h1>Proyecto Integrador Lab 03</h1>
    <p>Este proyecto integra todos los conceptos de Git y GitHub.</p>
    <p>Incluye: HTML, CSS, JavaScript y múltiples ramas.</p>
    
    <div id="app">
        <h2>Bienvenido</h2>
        <p>Cargando aplicación...</p>
    </div>
    
    <script src="app.js"></script>
</body>
</html>
"@ | Out-File index.html
```

**Verificar:**
```powershell
cat index.html
```

**Estado:** ✅ `index.html` creado

---

### PASO 4: Primer Commit

```powershell
git add index.html
git commit -m "Initial: Create index.html for integrated project"
```

**Resultado esperado:**
```
[main (root-commit) abc1111] Initial: Create index.html for integrated project
 1 file changed, 17 insertions(+)
 create mode 100644 index.html
```

**Estado:** ✅ Primer commit realizado

---

### PASO 5: Estandarizar Nombre de Rama a "main"

Asegúrate de que la rama principal se llama "main":

```powershell
git branch -M main
```

(Algunos sistemas crean "master" por defecto, este comando lo cambia a "main")

**Verificar:**
```powershell
git branch
```

**Resultado:** Solo `main` debe aparecer

**Estado:** ✅ Rama estandarizada a "main"

---

### PASO 6: Crear Repositorio Vacío en GitHub

1. Ve a https://github.com/new
2. **Repository name:** `lab03-integrador`
3. **Description:** "Proyecto integrador con ciclo de vida completo"
4. **Public:** Sí
5. **IMPORTANTE:** NO marques README, .gitignore, ni license
6. Haz clic en **"Create repository"**

**Estado:** ✅ Repositorio vacío en GitHub

---

### PASO 7: Conectar Local con GitHub

En tu terminal:

```powershell
git remote add origin https://github.com/[TU_USERNAME]/lab03-integrador.git
git remote -v
```

**Resultado esperado:**
```
origin  https://github.com/.../lab03-integrador.git (fetch)
origin  https://github.com/.../lab03-integrador.git (push)
```

**Estado:** ✅ Remoto configurado

---

### PASO 8: Push Inicial a GitHub

```powershell
git push -u origin main
```

**Se te pedirá Token PAT. Cópialo de Lab 00.**

**Resultado esperado:**
```
...
To https://github.com/.../lab03-integrador.git
 * [new branch]      main -> main
 * [upstream set]    main set up to track origin/main
```

**Estado:** ✅ Código enviado a GitHub

---

### PASO 9: Simular Cambios de Compañero (Crear estilos.css en GitHub)

1. Ve a https://github.com/[TU_USERNAME]/lab03-integrador
2. Haz clic en **"Add file"** → **"Create new file"**
3. **Nombre:** `estilos.css`
4. **Contenido:**

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Arial', sans-serif;
    background-color: #f5f5f5;
    color: #333;
}

h1 {
    color: #2c3e50;
    margin-bottom: 20px;
    border-bottom: 3px solid #3498db;
    padding-bottom: 10px;
}

#app {
    background-color: white;
    padding: 20px;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
    max-width: 600px;
    margin: 20px auto;
}

h2 {
    color: #3498db;
}

p {
    line-height: 1.6;
    margin-bottom: 10px;
}
```

5. Haz clic en **"Commit new file"**
6. Mensaje: "Style: Add CSS stylesheet for project"

**Estado:** ✅ `estilos.css` agregado a GitHub

---

### PASO 10: Sincronizar Local con Cambios Remotos

Regresa a tu terminal y sincroniza:

```powershell
git fetch origin
git pull origin main
```

**Resultado esperado:**
```
remote: Counting objects: 2, done.
Unpacking objects: 100% (2/2), done.
From https://github.com/.../lab03-integrador
   abc1111..def2222  main       -> origin/main
Updating abc1111..def2222
Fast-forward
 estilos.css | 30 +++++++++++++++++++++++++++++++
 1 file changed, 30 insertions(+)
 create mode 100644 estilos.css
```

**Verificar:**
```powershell
ls
cat estilos.css
```

**Resultado:** Ahora tenemos `estilos.css` localmente

**Estado:** ✅ Cambios remotos sincronizados

---

### PASO 11: Crear Rama Feature y Agregar Lógica JavaScript

```powershell
git switch -c feat/logica-js
```

Crea el archivo `app.js`:

```powershell
@"
// App.js - Lógica de aplicación para Lab 03

document.addEventListener('DOMContentLoaded', function() {
    console.log('✓ Aplicación cargada');
    
    const appDiv = document.getElementById('app');
    
    // Crear contenido dinámico
    const titulo = document.createElement('h3');
    titulo.textContent = 'Estado: Aplicación Inicializada';
    titulo.style.color = '#27ae60';
    
    const parrafo = document.createElement('p');
    parrafo.textContent = 'JavaScript está funcionando correctamente.';
    
    appDiv.appendChild(titulo);
    appDiv.appendChild(parrafo);
    
    // Información de fecha
    const fecha = new Date().toLocaleString('es-ES');
    const info = document.createElement('p');
    info.innerHTML = '<small>Última actualización: ' + fecha + '</small>';
    appDiv.appendChild(info);
});

// Función para pruebas en consola
function saludar(nombre) {
    return 'Hola, ' + nombre + ' desde Lab 03!';
}
"@ | Out-File app.js
```

**Verificar:**
```powershell
git status
cat app.js
```

**Estado:** ✅ `app.js` creado

---

### PASO 12: Commit de la Rama Feature

```powershell
git add app.js
git commit -m "feat: Add JavaScript application logic"
```

**Resultado esperado:**
```
[feat/logica-js abc3333] feat: Add JavaScript application logic
 1 file changed, 40 insertions(+)
 create mode 100644 app.js
```

**Estado:** ✅ Commit en rama feature

---

### PASO 13: Push de Rama Feature a GitHub

```powershell
git push -u origin feat/logica-js
```

**Resultado esperado:**
```
...
To https://github.com/.../lab03-integrador.git
 * [new branch]      feat/logica-js -> feat/logica-js
 * [upstream set]    feat/logica-js set up to track origin/feat/logica-js
```

**Estado:** ✅ Rama feature en GitHub

---

### PASO 14: Clonar a Nueva Ubicación (Simular Otra PC)

Retrocede un nivel y clona:

```powershell
cd ..
git clone https://github.com/[TU_USERNAME]/lab03-integrador.git pc-oficina
cd pc-oficina
```

**Resultado esperado:**
```
Cloning into 'pc-oficina'...
remote: Enumerating objects: 10, done.
Unpacking objects: 100% (10/3), done.
```

**Verificar archivos en nueva ubicación:**
```powershell
ls
cat index.html
cat estilos.css
cat app.js
```

**Resultado:** Todos los archivos de la rama `main` están presentes

**Estado:** ✅ Clonación exitosa

---

### PASO 15: Explorar Ramas en Ubicación Clonada

```powershell
git branch -a
```

**Resultado esperado:**
```
* main
  remotes/origin/main
  remotes/origin/feat/logica-js
```

---

### PASO 16: Cambiar a Rama Feature en Ubicación Clonada

Simula que el equipo en la oficina quiere revisar la rama feature:

```powershell
git switch -t origin/feat/logica-js
```

O:

```powershell
git switch feat/logica-js
```

**Resultado:**
```
branch 'feat/logica-js' set up to track 'origin/feat/logica-js'
Switched to a new branch 'feat/logica-js'
```

**Verificar:**
```powershell
git branch
cat app.js  # Debe mostrar la versión con lógica
```

**Estado:** ✅ Rama feature accesible desde ubicación clonada

---

## 📊 Diagrama de Proyecto Final

```
lab03-integrador (Local Original - en CD3-Arquite...)
├── .git/
│   ├── refs/
│   │   ├── heads/
│   │   │   ├── main
│   │   │   └── feat/logica-js
│   │   └── remotes/origin/
│   │       ├── main
│   │       └── feat/logica-js
│   └── objects/
├── index.html
├── estilos.css
└── app.js (solo en feat/logica-js)

GitHub (Remote)
├── main
│   ├── index.html
│   └── estilos.css
└── feat/logica-js
    ├── index.html
    ├── estilos.css
    └── app.js

pc-oficina/ (Clonado - otra PC simulada)
├── .git/
│   ├── refs/
│   │   ├── heads/
│   │   │   └── main
│   │   └── remotes/origin/
│   │       ├── main
│   │       └── feat/logica-js
│   └── objects/
├── index.html
├── estilos.css
└── app.js (solo si estás en feat/logica-js)
```

---

## 📈 Estadísticas Lab 03

| Métrica | Valor |
|---------|-------|
| Commits Totales | 2 (init + remoto) |
| Archivos Creados | 3 (html, css, js) |
| Ramas | 2 (main, feat/logica-js) |
| Ubicaciones | 2 (local + pc-oficina) |
| Cambios Remotos | 1 (estilos.css) |

---

## 📸 Entregable

**Archivo a capturar:** `IntegradorNube_TuNombre_TuApellido.png`

Abre VS Code mostrando:
1. Carpeta `pc-oficina` abierta (la ubicación clonada)
2. Archivos visibles: `index.html`, `estilos.css`, `app.js`
3. Rama activa en la esquina inferior-izquierda (puede ser `main` o `feat/logica-js`)

**Ejemplo de lo que debe verse:**
```
VS Code
├── Explorer
│   └── pc-oficina/
│       ├── .git/
│       ├── index.html ✓
│       ├── estilos.css ✓
│       └── app.js ✓
└── Status Bar
    └── Rama visible: main o feat/logica-js
```

---

## 🔑 Comandos Completos Lab 03

```powershell
# Crear y inicializar
mkdir lab03-integrador
cd lab03-integrador
git init
git config user.name "Tu Nombre"
git config user.email "email@ejemplo.com"

# Crear archivos y commit
# ... crear index.html ...
git add index.html
git commit -m "Initial: Create index.html"
git branch -M main

# Conectar a GitHub
git remote add origin https://github.com/.../lab03-integrador.git
git push -u origin main

# Fetch y pull de cambios remotos
git fetch origin
git pull origin main

# Rama feature
git switch -c feat/logica-js
# ... crear app.js ...
git add app.js
git commit -m "feat: Add JavaScript logic"
git push -u origin feat/logica-js

# Clonar a otra ubicación
cd ..
git clone https://github.com/.../lab03-integrador.git pc-oficina
cd pc-oficina
git branch -a
git switch feat/logica-js
```

---

## 💡 Conceptos Integrados en Lab 03

| Concepto | Uso | Resultado |
|----------|-----|-----------|
| `git init` | Crear repo | Carpeta .git creada |
| `git add` | Preparar cambios | Cambios en staging |
| `git commit` | Guardar cambios | Commit con SHA |
| `git push` | Enviar a remoto | Código en GitHub |
| `git fetch` | Descargar cambios | origin/main actualizado |
| `git pull` | Aplicar cambios | Rama local actualizada |
| `git switch -c` | Crear rama | Nueva rama creada |
| `git clone` | Copiar repo | Repo completo en nueva carpeta |

---

## ✅ Validación Final

- [ ] Carpeta `lab03-integrador` creada
- [ ] Git inicializado
- [ ] `index.html` creado y commiteado
- [ ] Rama renombrada a `main`
- [ ] Repositorio en GitHub creado
- [ ] Remoto configurado
- [ ] Push inicial a GitHub exitoso
- [ ] `estilos.css` agregado en GitHub (simular compañero)
- [ ] `git fetch` y `git pull` ejecutados
- [ ] Rama feature `feat/logica-js` creada
- [ ] `app.js` creado en rama feature
- [ ] Commit en rama feature realizado
- [ ] Push de rama feature exitoso
- [ ] Clonación a `pc-oficina` exitosa
- [ ] Rama feature accesible desde clonación
- [ ] Screenshot capturado

---

## 🚀 Lo que Aprendiste en Lab 03

✅ **Ciclo de vida completo de un proyecto Git**
```
init → add → commit → remote add → push → fetch → pull → branch → commit → push → clone
```

✅ **Sincronización multi-ubicación**
```
Cambios en GitHub ← → Sincronización Local ← → Rama Feature ← → Clonación Nueva PC
```

✅ **Profesionalismo**
- Nombres descriptivos de ramas (feat/...)
- Mensajes de commit claros
- Archivos organizados (HTML, CSS, JS)
- Múltiples ubicaciones simuladas

---

## 📝 Reflexión Final

Después de Lab 03, has experimentado:

1. **Cómo nace un proyecto:** `git init` → primer commit
2. **Cómo sube a la nube:** `git push` a GitHub
3. **Cómo colaboran equipos:** cambios remotos → sincronización
4. **Cómo desarrollar sin conflictos:** ramas feature
5. **Cómo trabajar desde múltiples lugares:** clonación

Esto es la **base del flujo profesional real en GitHub.**

---

## 🎓 Próximos Pasos (Después de los 4 Labs)

1. **Pull Requests:** Proponer cambios desde rama feature
2. **Code Review:** Revisar y comentar en PRs
3. **Merge:** Integrar rama feature a main
4. **Eliminación de Ramas:** Limpiar después de merge
5. **GitHub Pages:** Publicar proyecto web

---

**Lab 03 completado.** ✅

**¡Felicidades! Dominas Arquitectura de Remotos en Git y sincronización con GitHub.**

Todos los 4 labs completados = **Maestría en Git → GitHub**
