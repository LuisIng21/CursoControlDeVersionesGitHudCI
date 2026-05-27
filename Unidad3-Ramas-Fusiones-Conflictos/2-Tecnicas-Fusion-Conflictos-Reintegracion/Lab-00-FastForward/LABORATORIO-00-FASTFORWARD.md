# 🚀 LABORATORIO 00: Fast-Forward Merge (Fusión Limpia)

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Laboratorio:** 00  
**Duración:** 15-20 minutos  
**Nivel:** Principiante  
**Prerequisito:** GUIA-TECNICAS-FUSION.md - Paso 0-2

---

## 🎯 Objetivo

Dominar la **fusión más simple y limpia**: cuando una rama feature no tiene conflictos con main.

**Concepto Visual:**
```
main ───●──────────────────────
        │
        └─ feature/login ──────●
                              /
                    (merge aquí)
                              │
Resultado: main ─────────────●  ← Puntero se mueve (Fast-Forward)
```

---

## 📋 Pasos de Ejecución

### PASO 1: Crear Proyecto Base

```powershell
# Ubicación correcta
cd "C:\Users\luise\OneDrive\Documents\CURSOS CI\git\practicas de git\Unidad3-Ramas-Fusiones-Conflictos\2-Tecnicas-Fusion-Conflictos-Reintegracion\laboratorios-practicos"

# Crear directorio del lab
mkdir lab00-fastforward
cd lab00-fastforward

# Inicializar
git init
git config user.name "Tu Nombre"
git config user.email "tu@email.com"
```

### PASO 2: Crear Estructura Base

```powershell
# Crear .gitignore
@"
node_modules/
dist/
*.log
.env
"@ | Out-File .gitignore

# Crear index.html
@"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Lab 00 - Fast-Forward</title>
</head>
<body>
    <h1>Bienvenido</h1>
    <p>Este es el proyecto base para Lab 00.</p>
</body>
</html>
"@ | Out-File index.html

# Crear README
@"
# Lab 00: Fast-Forward Merge

Demostración de fusión limpia sin conflictos.
"@ | Out-File README.md
```

### PASO 3: Commit Base

```powershell
git add .
git commit -m "init: estructura base del proyecto"
```

**Resultado esperado:**
```
[main (root-commit) a1b2c3d] init: estructura base del proyecto
 3 files changed, 26 insertions(+)
 create mode 100644 .gitignore
 create mode mode 100644 README.md
 create mode 100644 index.html
```

### PASO 4: Crear Rama Feature

```powershell
# Crear y cambiar a rama
git switch -c feature/login

# Verificar
git branch
```

**Resultado:**
```
  main
* feature/login
```

### PASO 5: Desarrollar en Feature

```powershell
# Crear login.html
@"
<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
    <style>
        body { font-family: Arial; margin: 40px; }
        .form-container { max-width: 400px; border: 1px solid #ccc; padding: 20px; }
        input { display: block; margin: 10px 0; width: 100%; }
        button { background-color: #007bff; color: white; padding: 10px 20px; cursor: pointer; }
    </style>
</head>
<body>
    <div class="form-container">
        <h2>Ingresar al Sistema</h2>
        <form>
            <input type="email" placeholder="Email" required />
            <input type="password" placeholder="Contraseña" required />
            <button type="submit">Ingresar</button>
        </form>
    </div>
</body>
</html>
"@ | Out-File login.html

git add login.html
git commit -m "feat: agregar módulo de login"
```

### PASO 6: Crear Archivo de Servicios

```powershell
# Crear auth.js
@"
// Servicios de autenticación
class AuthService {
    constructor() {
        this.users = [];
    }

    register(email, password) {
        const user = {
            id: this.users.length + 1,
            email,
            password: this._hashPassword(password)
        };
        this.users.push(user);
        return user;
    }

    login(email, password) {
        const user = this.users.find(u => u.email === email);
        if (user && this._validatePassword(password, user.password)) {
            return { success: true, user };
        }
        return { success: false };
    }

    _hashPassword(password) {
        return Buffer.from(password).toString('base64');
    }

    _validatePassword(password, hash) {
        return this._hashPassword(password) === hash;
    }
}

module.exports = AuthService;
"@ | Out-File auth.js

git add auth.js
git commit -m "feat: agregar servicio de autenticación"
```

### PASO 7: Verificar Estado

```powershell
# Ver commits en la rama
git log --oneline

# Ver ramas
git branch
```

**Resultado esperado:**
```
abc3d4e feat: agregar servicio de autenticación
def2c1b feat: agregar módulo de login
a1b2c3d init: estructura base del proyecto

  main
* feature/login
```

### PASO 8: FUSIONAR (Fast-Forward)

```powershell
# Volver a main
git switch main

# Verificar que estamos en main
git branch

# Ejecutar merge
git merge feature/login
```

**Resultado esperado (Fast-Forward):**
```
Updating a1b2c3d..abc3d4e
Fast-forward
 auth.js  | 40 ++++++++++++++++++++++++++++++++
 login.html | 20 ++++++++++++++++++
 2 files changed, 60 insertions(+)
 create mode 100644 auth.js
 create mode 100644 login.html
```

### PASO 9: Verificar Merge

```powershell
# Ver que main tiene los cambios
git log --oneline

# Ver archivos
ls
```

**Resultado:**
```
abc3d4e feat: agregar servicio de autenticación
def2c1b feat: agregar módulo de login
a1b2c3d init: estructura base del proyecto

auth.js
index.html
login.html
README.md
.gitignore
```

### PASO 10: Visualizar DAG

```powershell
git log --all --decorate --oneline --graph
```

**Resultado esperado (línea recta perfecta):**
```
* abc3d4e (HEAD -> main, feature/login) feat: agregar servicio de autenticación
* def2c1b feat: agregar módulo de login
* a1b2c3d init: estructura base del proyecto
```

✅ **¡Sin bifurcaciones! Historial lineal perfecto.**

### PASO 11: Limpiar Rama Feature

```powershell
# Ya no necesitamos feature/login
git branch -d feature/login

# Verificar
git branch
```

**Resultado:**
```
* main
```

---

## 🔍 Validación del Lab

### Checklist

- [ ] Proyecto inicializado con `git init`
- [ ] Commit base creado
- [ ] Rama `feature/login` creada exitosamente
- [ ] 2 commits agregados en feature
- [ ] Merge ejecutado sin conflictos
- [ ] Resultado: Fast-Forward
- [ ] Historial completamente lineal

### Comando de Verificación Final

```powershell
git log --all --decorate --oneline --graph
```

Debe mostrar una **línea recta vertical** sin bifurcaciones.

---

## 📸 Entregable

**Captura de pantalla requerida:** `lab00-fastforward-dag.png`

```powershell
# Tomar screenshot de:
git log --all --decorate --oneline --graph
```

**Lo que debe verse:**
```
Línea vertical perfecta:
* abc3d4e (HEAD -> main, feature/login) feat: ...
* def2c1b feat: ...
* a1b2c3d init: ...
```

---

## 💡 Conceptos Clave

### Fast-Forward
Cuando un merge no requiere un "commit de fusión" porque el historial es lineal.

```
ANTES:        main ──────●
                          │
                feature ──●

DESPUÉS:      main ──────●──────● (puntero avanza)
                                 │
                        feature ──● (mismo commit)
```

### Nunca Hay Conflicto en Fast-Forward
Porque solo estamos moviendo el puntero, no mezclando código.

### Rama Feature Limpia
Después de merge, podemos eliminar con seguridad `git branch -d feature/login`.

---

## ⏭️ Siguiente Laboratorio

Completa este lab y sigue con:
**[LABORATORIO-01-3WAY-MERGE.md](LABORATORIO-01-3WAY-MERGE.md)**

En el próximo lab crearemos divergencia intencional para aprender **3-Way Merge**.

---

**Lab 00 Completado.** ✅
