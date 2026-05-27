# 🌐 ARQUITECTURA DE REMOTOS EN GIT Y SINCRONIZACIÓN CON GITHUB

**Tema Central:** Arquitectura de Remotos en GIT y Sincronización con GitHub  
**Fecha:** 26/05/2026  
**Estado:** ✅ Serie de 4 Laboratorios  

---

## 📚 Estructura de la Serie

Esta serie de laboratorios te enseña cómo trabajar profesionalmente con GitHub, desde la creación de cuenta hasta dominar la sincronización entre múltiples máquinas.

```
arquitectura-remotos-github/
├── Lab-00-Identidad-Seguridad/          (GitHub + Token PAT)
├── Lab-01-Arquitectura-Remota/          (Local → Remoto)
├── Lab-02-Flujo-Diario-Branching/       (Fetch, Pull, Feature Branches)
├── Lab-03-Integrador-Completo/          (Ciclo completo + Clonación)
└── GUIA-ARQUITECTURA-REMOTOS.md         (Este archivo)
```

---

## 🎯 Laboratorios

### **LAB 00: Identidad, Seguridad y Exploración**

**Objetivo:** Preparar tu identidad en GitHub y configurar autenticación segura.

#### Pasos:
1. Crear cuenta en GitHub
2. Crear repositorio `mi-primer-proyecto`
3. Editar README.md con Markdown
4. Generar Token PAT (Personal Access Token)

#### Entregable:
- **Screenshot:** `GitHubIntro_TuNombre_TuApellido.png`

---

### **LAB 01: Arquitectura Remota y Sincronización**

**Objetivo:** Conectar un proyecto local con GitHub (push inicial).

#### Pasos:
1. Crear carpeta local `app-en-la-nube`
2. Inicializar Git (`git init`)
3. Crear `index.html`
4. Hacer primer commit
5. Conectar a GitHub (`git remote add origin`)
6. Hacer push (`git push -u origin main`)

#### Flujo:
```
Mi Computadora (Local)
    ↓ git init
    ↓ git add, commit
    ↓ git remote add origin
    ↓ git push -u origin main
GitHub (Remoto)
```

#### Entregable:
- **Screenshot:** `RemotosYClonacion_TuNombre_TuApellido.png`
- Mostrar clonación exitosa en carpeta `app-recuperada`

---

### **LAB 02: Flujo Diario y Branching**

**Objetivo:** Dominar el flujo diario: fetch, pull, branching, push.

#### Pasos:
1. Editar `index.html` en GitHub (simular compañero)
2. En local: `git fetch origin`
3. En local: `git pull origin main`
4. Crear rama feature: `git switch -c feat/aporte-local`
5. Modificar `index.html` localmente
6. Hacer commit
7. Hacer push: `git push -u origin feat/aporte-local`

#### Flujo:
```
GitHub (cambios)
    ↓ git fetch
    ↓ git pull
Mi Computadora (actualizado)
    ↓ git switch -c feat/...
    ↓ (trabajo aislado)
    ↓ git commit
    ↓ git push -u origin feat/...
GitHub (rama feature)
```

#### Entregable:
- **Screenshot:** `FlujoDiario_TuNombre_TuApellido.png`
- Mostrar VS Code con rama `feat/aporte-local` activa

---

### **LAB 03: Proyecto Integrador Completo**

**Objetivo:** Ciclo de vida completo: init → push → sincronización → branching → clonación.

#### Pasos:
1. Crear carpeta `lab03-integrador`
2. `git init` + crear `index.html` + first commit
3. `git branch -M main` (estandarizar nombre)
4. Crear repo en GitHub y conectar
5. `git push -u origin main`
6. Crear archivo `estilos.css` desde GitHub
7. Local: `git fetch` + `git pull origin main`
8. Crear rama `feat/logica-js` + crear `app.js`
9. `git commit` + `git push -u origin feat/logica-js`
10. Simular otra PC: `git clone <url> pc-oficina`

#### Flujo:
```
Nacimiento Local
    ↓ git init, commit
    ↓ git push -u origin main (GitHub)
    ↓
Sincronización (compañero agrega estilos.css)
    ↓ git fetch + pull
    ↓
Feature Branch (logica-js)
    ↓ git switch -c feat/logica-js
    ↓ git push -u origin
    ↓
Clonación (otra PC)
    ↓ git clone (pc-oficina)
```

#### Entregable:
- **Screenshot:** `IntegradorNube_TuNombre_TuApellido.png`
- Mostrar `pc-oficina` con proyecto clonado exitosamente

---

## 📋 Archivos de Referencia

| Lab | Carpeta | Archivos Clave |
|-----|---------|----------------|
| 00 | `Lab-00-Identidad-Seguridad` | guia-lab00.md |
| 01 | `Lab-01-Arquitectura-Remota` | guia-lab01.md, app-en-la-nube/ |
| 02 | `Lab-02-Flujo-Diario-Branching` | guia-lab02.md, app-en-la-nube/ |
| 03 | `Lab-03-Integrador-Completo` | guia-lab03.md, lab03-integrador/ |

---

## 🔐 Conceptos Clave

### Remote
Un "remoto" es una referencia a un repositorio en la nube (GitHub). 
```bash
git remote add origin https://github.com/username/repo.git
```

### Origin
El nombre predeterminado para el repositorio principal en GitHub.
```bash
git push origin main
```

### Token PAT
Contraseña de seguridad generada en GitHub (no uses contraseña real).
- Configuración: Settings → Developer settings → Personal access tokens
- Permiso: `repo` (acceso a repositorios)

### Branch (Rama)
Entorno aislado para trabajar sin afectar `main`.
```bash
git switch -c feat/nombre
```

### Fetch vs Pull
- **Fetch:** Descarga cambios SIN aplicarlos (inspecciona primero)
- **Pull:** Descarga Y aplica cambios (git fetch + git merge)

---

## 📊 Estadísticas por Laboratorio

| Lab | Commits | Ramas | Files | Tiempo |
|-----|---------|-------|-------|--------|
| 00 | 1-2 | main | README.md | 15 min |
| 01 | 2-3 | main | index.html | 20 min |
| 02 | 3-4 | main + feat/... | index.html | 25 min |
| 03 | 5+ | main + feat/... | 3+ files | 40 min |

**Total:** ~100 minutos de práctica

---

## 💡 Lecciones Clave

### 1. GitHub es tu Servidor
Tu computadora local es independiente. GitHub almacena el código en la nube.

### 2. Remote = URL
```bash
git remote add origin <URL>
git remote -v  # Ver todos los remotes
```

### 3. Push Envia, Pull Recibe
```bash
git push origin main    # Envía a GitHub
git pull origin main    # Recibe de GitHub
```

### 4. Main es Sagrado
Nunca trabajes directamente en `main`. Usa ramas feature.

### 5. Token > Contraseña
GitHub requiere Token PAT, no contraseña real, por seguridad.

---

## ✅ Validación Final

Después de completar todos los labs:

- [ ] Entiendo qué es un "remote"
- [ ] Puedo hacer push y pull
- [ ] Sé cuándo usar fetch vs pull
- [ ] Uso ramas feature correctamente
- [ ] Puedo clonar un repositorio
- [ ] He creado repositorio en GitHub

Si marcaste todos ✅, **dominas Arquitectura de Remotos en Git.**

---

## 🚀 Próximos Pasos

1. **Pull Requests:** Proponer cambios desde rama feature
2. **Code Review:** Revisar PRs de compañeros
3. **Merge Strategies:** Entender FF, no-FF, squash
4. **GitHub Actions:** Automatizar tests en cada push

---

**Comienza con Lab 00. ¡Adelante!**
