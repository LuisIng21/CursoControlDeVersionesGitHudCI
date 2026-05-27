# 🎓 ÍNDICE PRINCIPAL - Flujos de Trabajo Git para Full Stack

**Fecha de Completación:** 26/05/2026  
**Ubicación:** Unidad4-Colaboracion-GitHub / 2-Modelos-Colaboracion / modelos-colaboracion-git  
**Estado:** ✅ 100% Completado

---

## 📚 Contenido de la Guía

Esta serie de laboratorios progresivos te enseña a dominar la **gobernanza de código** desde local hasta remoto, pasando por flujos de open source y colaboración empresarial.

---

## 🚀 Laboratorios Disponibles

### [PASO 1: De Local a Remoto](./lab01-primer-push/)
**Duración:** 30 minutos | **Nivel:** Principiante

Aprende a conectar tu computadora local con un repositorio remoto simulando GitHub.

**Temas:**
- Inicializar Git (`git init`)
- Crear commits (`git add`, `git commit`)
- Conectar repositorio remoto (`git remote add origin`)
- Hacer tu primer push (`git push -u origin main`)

**Archivo de referencia:** [lab01-primer-push/README.md](./lab01-primer-push/README.md)

---

### [PASO 2: Fork Workflow / Open Source](./lab02-fork-workflow/)
**Duración:** 45 minutos | **Nivel:** Intermedio

Domina el modelo de contribución a proyectos open source sin permisos directos.

**Arquitectura:**
```
Proyecto Oficial (upstream)
    ↑
    │ pull (sincronización)
    │
Tu Fork Personal (origin)
    ↑
    │ push (cambios)
    │
Tu Computadora Local (contribuidor)
```

**Temas:**
- Crear fork personal (`git clone`)
- Configurar múltiples remotes (`git remote add upstream`)
- Sincronizar desde upstream (`git pull upstream main`)
- Crear rama feature (`git switch -c feat/...`)
- Simular Pull Request workflow

**Archivo de referencia:** [lab02-fork-workflow/](./lab02-fork-workflow/)

---

### [PASO 3: Colaboración Directa y Conflictos](./lab03-colaboracion-directa/)
**Duración:** 60 minutos | **Nivel:** Avanzado

Simula un entorno corporativo con dos desarrolladores generando y resolviendo conflictos.

**Escenario:**
- **Alice:** Optimiza configuración del servidor
- **Bob:** Diseña base de datos
- **Resultado:** Merge conflict que se resuelve consensuadamente

**Temas:**
- Clonar repositorio compartido
- Identificar y resolver merge conflicts
- Crear merge commits significativos
- Usar ramas feature para seguridad
- Coordinar cambios entre desarrolladores

**Archivo de referencia:** [lab03-colaboracion-directa/](./lab03-colaboracion-directa/)

---

## 📖 Documentación Principal

### [RESUMEN-LABORATORIOS.md](./RESUMEN-LABORATORIOS.md)
Documento completo (~200 líneas) que contiene:

- Estructura de cada laboratorio
- Timeline detallado de cada paso
- Commits realizados y SHAs
- Competencias adquiridas por nivel
- Comandos clave utilizados
- Lecciones y próximos pasos

**⭐ RECOMENDACIÓN:** Lee este archivo después de completar los laboratorios para consolidar aprendizaje.

---

## 🎯 Flujos Git Dominados

### 1. Local → Remoto (Push Flow)
```bash
Local: main (88a3aaf)
         ↓ git push -u origin main
Remoto: main (88a3aaf) ✓
```

### 2. Upstream ← Personal → Local (Fork Flow)
```bash
Upstream: main ← [merge] ← Origin (fork)
                            ↑
                        Local: feat/...
```

### 3. Shared Repository + Merge Conflicts
```bash
Alice: main → [push] → Shared Repo
                            ↑
                        [pull]
Bob: main ← [CONFLICT]
              ↓
         [resolve]
              ↓
         [merge commit]
              ↓
Shared: merged version
```

---

## 💡 Comparativa de Modelos

| Aspecto | Local→Remoto | Fork | Compartido |
|---------|-------------|------|-----------|
| **Complejidad** | Básica | Media | Alta |
| **Remotes** | 1 | 2+ | 1 |
| **Conflictos** | Ninguno | Revisados | Frecuentes |
| **Uso** | Individual | Open Source | Empresa |
| **Seguridad** | Normal | Alta | Media |

---

## 🛠️ Herramientas y Tecnología

### Requisitos
- ✅ Git (v2.30+)
- ✅ Terminal/PowerShell
- ✅ Editor de texto

### Ambiente de Prueba
- **Local:** Tu computadora
- **Remoto:** Repositorios bare simulados (no necesita GitHub real)
- **Desarrolladores:** Simulados con múltiples directorios

### Comandos Esenciales
```bash
# Setup
git init                                # Inicializar repositorio
git clone <url>                        # Clonar repositorio
git remote add <name> <url>           # Agregar remoto

# Desarrollo
git add <archivo>                      # Preparar cambios
git commit -m "mensaje"                # Crear commit
git switch -c <rama>                   # Crear rama

# Sincronización
git push origin <rama>                 # Enviar cambios
git pull origin <rama>                 # Descargar cambios
git pull upstream <rama>               # Sincronizar upstream

# Resolución
git status                             # Ver estado
git diff                               # Ver cambios
# (editar archivo manualmente)
git add <archivo>                      # Marcar resuelto
git commit -m "Resolve conflict: ..."  # Commit de merge
```

---

## 📊 Estadísticas de Ejecución

| Métrica | Valor |
|---------|-------|
| Laboratorios | 3/3 (100%) |
| Pasos | 27+ ejecutados |
| Commits | 8+ realizados |
| Repositorios | 9 creados |
| Desarrolladores | 4 simulados |
| Conflictos | 1 (resuelto) |
| Ramas Feature | 2+ creadas |

---

## 🎓 Competencias Adquiridas

### Nivel 1: Básico
- ✅ Inicializar Git en proyecto local
- ✅ Crear y commitear cambios
- ✅ Entender el ciclo add → commit

### Nivel 2: Intermedio
- ✅ Conectar repositorio remoto
- ✅ Hacer push y pull
- ✅ Crear ramas locales
- ✅ Entender remotes (origin)

### Nivel 3: Avanzado
- ✅ Configurar múltiples remotes (origin + upstream)
- ✅ Fork workflow completo
- ✅ Pull requests y code review
- ✅ Resolver merge conflicts

### Nivel 4: Experto
- ✅ Coordinar conflictos en equipo
- ✅ Crear merge commits significativos
- ✅ Feature branches para seguridad
- ✅ Entender gobernanza de código

---

## 🔄 Cómo Navegar Esta Guía

### Opción 1: Aprender Secuencialmente
1. Lee este índice
2. Ejecuta PASO 1 (30 min)
3. Ejecuta PASO 2 (45 min)
4. Ejecuta PASO 3 (60 min)
5. Lee RESUMEN-LABORATORIOS.md

### Opción 2: Enfoque por Interés
1. **Solo local→remoto?** → PASO 1
2. **Quiero contribuir a open source?** → PASO 2
3. **Trabajo en equipo?** → PASO 3

### Opción 3: Repaso Rápido
- Lee RESUMEN-LABORATORIOS.md directamente
- Revisa los commits en cada lab
- Observa la estructura de directorios

---

## ✅ Validación Final

Después de completar esta serie:

- [ ] Entiendo flujo local→remoto
- [ ] Puedo crear fork y hacer PR
- [ ] Resuelvo merge conflicts
- [ ] Uso ramas feature correctamente
- [ ] Conozco arquitectura de remotes
- [ ] Sé cuándo usar cada modelo

Si marcaste todos ✅, **has dominado flujos Git profesionales.**

---

## 🚀 Próximos Pasos

### Después de Esta Serie

1. **Repetir en GitHub Real**
   - Crea cuenta en github.com
   - Fork un proyecto real
   - Haz una contribución genuina

2. **Estudiar Rebase Seguro**
   - Cuándo usar rebase (nunca en main)
   - Rebase interactivo en ramas personales
   - Diferencia entre rebase y merge

3. **CI/CD Integration**
   - Tests automáticos en PRs
   - Checks antes de merge
   - Workflows de GitHub Actions

4. **Arquitectura de Remotes**
   - Multiple upstreams
   - Repos espejo
   - Estrategias de sincronización

---

## 📝 Referencias Rápidas

### Archivos Clave
- `RESUMEN-LABORATORIOS.md` - Documentación principal
- `lab01-primer-push/README.md` - Descripción Lab 1
- `lab02-fork-workflow/*/` - Estructura Lab 2
- `lab03-colaboracion-directa/*/` - Estructura Lab 3

### Ubicación
```
Unidad4-Colaboracion-GitHub/
└── 2-Modelos-Colaboracion/
    └── modelos-colaboracion-git/  ← ESTÁS AQUÍ
        ├── lab01-primer-push/
        ├── lab02-fork-workflow/
        ├── lab03-colaboracion-directa/
        └── RESUMEN-LABORATORIOS.md
```

---

## ❓ Preguntas Frecuentes

**P: ¿Necesito GitHub para hacer estos labs?**  
R: No. Los labs usan repositorios bare simulados. Perfectos para aprender sin cuenta.

**P: ¿Puedo hacer los labs varias veces?**  
R: Sí. Cada lab es independiente. Crea nuevas carpetas para repetir.

**P: ¿Cuánto tiempo toma todo?**  
R: 2.5 horas (30+45+60 minutos) + 30 min de repaso.

**P: ¿Qué es un repositorio bare?**  
R: Repo sin árbol de trabajo. Simula GitHub. Creado con `git init --bare`.

**P: ¿Cómo resuelvo merge conflicts?**  
R: Edita el archivo manualmente, quita marcadores Git, commit con mensaje claro.

---

## 🎉 ¡Bienvenido!

Has comenzado una progresión que te llevará de **desarrollador local** a **profesional Full Stack colaborativo**.

Dominar Git es el superpoder de la programación moderna.

---

**Última actualización:** 26/05/2026  
**Versión:** 1.0 - Guía Completa  
**Estado:** ✅ Todos los laboratorios ejecutados y validados

---

*Continúa con el primer laboratorio cuando estés listo. ¡Adelante!*
