# 📑 ÍNDICE - Arquitectura de Remotos en Git y Sincronización con GitHub

**Estado:** ✅ Series de 4 Laboratorios Completada  
**Fecha:** 26/05/2026  
**Nivel:** Principiante a Intermedio  

---

## 🎯 Objetivo General

Dominar la **arquitectura de repositorios remotos en Git** y la **sincronización profesional con GitHub**, progresando desde la creación de una cuenta hasta la gestión de proyectos multi-ubicación.

---

## 📚 Estructura de Labs

```
INDICE.md ← Estás aquí
│
├── Lab-00-Identidad-Seguridad/
│   └── guia-lab00.md ..................... GitHub Account + PAT Token
│
├── Lab-01-Arquitectura-Remota/
│   └── guia-lab01.md ..................... Local → Push a GitHub
│
├── Lab-02-Flujo-Diario-Branching/
│   └── guia-lab02.md ..................... Fetch, Pull, Feature Branches
│
└── Lab-03-Integrador-Completo/
    └── guia-lab03.md ..................... Ciclo Completo + Clonación
```

---

## 🚀 Navegación Rápida

### Para Empezar: Lee PRIMERO

1. **[GUIA-ARQUITECTURA-REMOTOS.md](GUIA-ARQUITECTURA-REMOTOS.md)**
   - Visión general de todos los labs
   - Conceptos clave (Remote, Origin, Token, Branch)
   - Timeline de aprendizaje

### Luego: Sigue Este Orden

2. **[Lab 00: Identidad, Seguridad y Exploración](Lab-00-Identidad-Seguridad/guia-lab00.md)**
   - ⏱️ 15-20 minutos
   - 🎯 Crear cuenta GitHub, repositorio, Token PAT
   - 🏆 Entregable: Screenshot README profesional

3. **[Lab 01: Arquitectura Remota y Sincronización](Lab-01-Arquitectura-Remota/guia-lab01.md)**
   - ⏱️ 20-25 minutos
   - 🎯 Crear proyecto local, push inicial, clonación
   - 🏆 Entregable: Screenshot clonación exitosa

4. **[Lab 02: Flujo Diario y Branching](Lab-02-Flujo-Diario-Branching/guia-lab02.md)**
   - ⏱️ 25-30 minutos
   - 🎯 Fetch, Pull, crear rama feature, push
   - 🏆 Entregable: Screenshot rama feature activa en VS Code

5. **[Lab 03: Proyecto Integrador Completo](Lab-03-Integrador-Completo/guia-lab03.md)**
   - ⏱️ 40-50 minutos
   - 🎯 Ciclo de vida completo, sincronización, clonación multi-PC
   - 🏆 Entregable: Screenshot pc-oficina clonada

---

## 📊 Comparativa de Labs

| Lab | Enfoque | Tiempo | Dificultad | Key Skill |
|-----|---------|--------|-----------|-----------|
| 00 | Identidad & Seguridad | 15 min | ⭐ | Token PAT |
| 01 | Local → Remoto | 20 min | ⭐⭐ | Push Inicial |
| 02 | Flujo Diario | 25 min | ⭐⭐⭐ | Branching |
| 03 | Integrador Completo | 40 min | ⭐⭐⭐ | Multi-ubicación |

**Total:** ~130 minutos (2 horas 10 minutos)

---

## 🎓 Árbol de Conceptos

```
Git & GitHub
├── Conceptos Básicos (Lab 00)
│   ├── Cuenta GitHub
│   ├── Token PAT
│   └── README.md
│
├── Remoto (Lab 01)
│   ├── git init
│   ├── git add / commit
│   ├── git remote add origin
│   ├── git push -u origin main
│   └── git clone
│
├── Branching (Lab 02)
│   ├── git fetch
│   ├── git pull
│   ├── git switch -c (crear rama)
│   └── git push -u origin (rama feature)
│
└── Integración (Lab 03)
    ├── Ciclo Vida Completo
    ├── Sincronización Multi-ubicación
    ├── Colaboración Simulada
    └── Clonación a Nueva PC
```

---

## 🔐 Información Importante

### Requisitos Previos

- ✅ Git instalado en tu máquina
- ✅ PowerShell o Terminal disponible
- ✅ Navegador web (Chrome, Firefox, Edge, etc.)
- ✅ Correo electrónico válido
- ✅ Acceso a internet

### Contraseña vs Token

| Elemento | Laboratorio 00-03 | Uso |
|----------|------------------|-----|
| **GitHub Password** | ❌ NO usar | Contraseña de cuenta (inseguro) |
| **Token PAT** | ✅ USAR | Para terminal (seguro) |

**El Token PAT se genera en Lab 00 y se usa en Labs 01-03.**

---

## 📋 Checklist Progreso

### Lab 00: Identidad ✅
- [ ] Cuenta GitHub creada
- [ ] Repositorio `mi-primer-proyecto` creado
- [ ] README.md editado con Markdown
- [ ] Token PAT generado
- [ ] Screenshot: GitHubIntro_TuNombre_TuApellido.png

### Lab 01: Arquitectura Remota ✅
- [ ] Carpeta `app-en-la-nube` creada
- [ ] Git inicializado
- [ ] index.html creado
- [ ] Commit inicial realizado
- [ ] Repositorio en GitHub creado (vacío)
- [ ] Remoto conectado
- [ ] Push exitoso
- [ ] Clonación a `app-recuperada` exitosa
- [ ] Screenshot: RemotosYClonacion_TuNombre_TuApellido.png

### Lab 02: Flujo Diario ✅
- [ ] Cambios editados en GitHub (simular compañero)
- [ ] git fetch ejecutado
- [ ] git pull ejecutado
- [ ] Rama feature creada: `feat/aporte-local`
- [ ] Cambios realizados en rama feature
- [ ] Commit en rama feature
- [ ] Push de rama feature
- [ ] Rama visible en GitHub
- [ ] VS Code muestra rama activa
- [ ] Screenshot: FlujoDiario_TuNombre_TuApellido.png

### Lab 03: Integrador Completo ✅
- [ ] Carpeta `lab03-integrador` creada
- [ ] Git inicializado
- [ ] index.html creado y commiteado
- [ ] Rama renombrada a `main`
- [ ] Repositorio en GitHub creado
- [ ] Push inicial exitoso
- [ ] estilos.css agregado en GitHub
- [ ] Sincronización local (fetch + pull)
- [ ] Rama feature `feat/logica-js` creada
- [ ] app.js creado y commiteado
- [ ] Push de rama feature
- [ ] Clonación a `pc-oficina` exitosa
- [ ] Rama feature accesible desde clonación
- [ ] Screenshot: IntegradorNube_TuNombre_TuApellido.png

---

## 🎬 Flujos de Trabajo Aprendidos

### Flujo 1: Push Inicial (Lab 01)
```powershell
git init
git add archivo
git commit -m "mensaje"
git remote add origin <URL>
git push -u origin main
```

### Flujo 2: Sincronización + Branching (Lab 02)
```powershell
git fetch origin
git pull origin main
git switch -c feat/nombre
# modificar archivos
git add .
git commit -m "mensaje"
git push -u origin feat/nombre
```

### Flujo 3: Clonación (Lab 01, 03)
```powershell
git clone <URL> nombre-carpeta
cd nombre-carpeta
git branch -a
git switch rama-deseada
```

---

## 💡 Preguntas Frecuentes

### ¿Cuál es la diferencia entre fetch y pull?
- **Fetch:** Solo descarga cambios remotos (no modifica tu rama local)
- **Pull:** Descarga Y aplica cambios (git fetch + git merge)

### ¿Cuándo uso ramas feature?
- Siempre que desarrolles una funcionalidad nueva
- Mantienen `main` estable
- Ejemplo: `feat/logica-js`, `feat/formulario`

### ¿Qué es origin?
- Es el nombre del repositorio remoto principal en GitHub
- Se configura con: `git remote add origin <URL>`
- Se usa en: `git push origin main`

### ¿Cómo accedo a una rama remota en una clonación?
```powershell
git switch -t origin/feat/nombre
# O simplemente:
git switch feat/nombre
```

### ¿Puedo tener múltiples remotes?
Sí, aunque no se cubre en estos labs:
```powershell
git remote add origin <URL>      # Remoto principal
git remote add upstream <URL>    # Remoto oficial (fork workflow)
```

---

## 📈 Estadísticas Series

| Métrica | Valor |
|---------|-------|
| **Labs Totales** | 4 |
| **Duración Total** | ~2.5 horas |
| **Archivos Guía** | 4 |
| **Conceptos Cubiertos** | 15+ |
| **Comandos Git** | 12 principales |
| **Screenshots Requeridos** | 4 |

---

## 🏆 Logros Esperados Después de Series

✅ Crear cuenta GitHub profesional  
✅ Generar y usar Token PAT  
✅ Inicializar proyecto local y conectar con GitHub  
✅ Hacer push inicial exitoso  
✅ Sincronizar cambios remotos (fetch/pull)  
✅ Crear y trabajar en ramas feature  
✅ Colaborar en equipo (simular)  
✅ Clonar repositorio a múltiples ubicaciones  
✅ Entender arquitectura local-remoto  
✅ Dominar flujo diario profesional  

---

## 🔗 Enlaces Útiles

- **GitHub Web:** https://github.com
- **Git Documentation:** https://git-scm.com/doc
- **GitHub Help:** https://docs.github.com

---

## 📞 Soporte

Si tienes dudas en algún lab:

1. **Lee la guía del lab completa** (a veces la respuesta está más adelante)
2. **Revisa los conceptos clave** en la sección correspondiente
3. **Ejecuta los comandos paso a paso** (no los copies todos de una)
4. **Verifica en GitHub** que los cambios se reflejen

---

## ✨ Próximas Series

Después de dominar esto, puedes aprender:

1. **Pull Requests & Code Review**
2. **GitHub Actions (CI/CD)**
3. **Colaboración en Equipos Grandes**
4. **Git Workflows Avanzados**

---

## 📝 Registro de Sesiones

| Fecha | Lab | Duración | Completado |
|-------|-----|----------|-----------|
| 26/05 | 00 | 15 min | ✓ |
| 26/05 | 01 | 20 min | ✓ |
| 26/05 | 02 | 25 min | ✓ |
| 26/05 | 03 | 40 min | ✓ |

---

**Creado:** 26/05/2026  
**Última actualización:** 26/05/2026  
**Versión:** 1.0

---

## 🚀 ¡Empecemos!

**Comienza aquí:** [Lab 00: Identidad, Seguridad y Exploración](Lab-00-Identidad-Seguridad/guia-lab00.md)

¿Preguntas? Revisa [GUIA-ARQUITECTURA-REMOTOS.md](GUIA-ARQUITECTURA-REMOTOS.md) primero.
