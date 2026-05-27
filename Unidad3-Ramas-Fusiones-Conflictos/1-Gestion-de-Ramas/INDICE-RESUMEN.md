# 📑 ÍNDICE Y NAVEGACIÓN: Módulo 1 - Gestión de Ramas y el Puntero HEAD

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Módulo:** 1 - Gestión de Ramas y el Puntero HEAD  
**Versión:** 1.0  
**Última actualización:** 2026-05-26

---

## 🗂️ Estructura de Módulo 1

```
1-Gestion-de-Ramas/
├─ 📄 GUIA-GESTION-RAMAS.md          (Guía maestra - LEER PRIMERO)
├─ 📄 INDICE-RESUMEN.md              (Este archivo)
│
├─ 📁 Lab-00-Ramas-HEAD/
│  ├─ 📄 LABORATORIO-00-RAMAS-HEAD.md
│  └─ 📊 Ejecutado: laboratorios-practicos/lab00-ramas-head/
│
├─ 📁 Lab-01-Operaciones-Ramas/
│  ├─ 📄 LABORATORIO-01-OPERACIONES.md (Por crear)
│  └─ 📊 Ejecutar: laboratorios-practicos/lab01-operaciones-ramas/
│
├─ 📁 Lab-02-Proteccion-Ramas/
│  ├─ 📄 LABORATORIO-02-PROTECCION.md (Por crear)
│  └─ 📊 Ejecutar: laboratorios-practicos/lab02-proteccion-ramas/
│
└─ 📁 laboratorios-practicos/
   ├─ lab00-ramas-head/        ✅ COMPLETO
   ├─ lab01-operaciones-ramas/ ⏳ Por ejecutar
   └─ lab02-proteccion-ramas/  ⏳ Por ejecutar
```

---

## 📚 Guía de Lectura y Ejecución

### Paso 1️⃣ : PREPARACIÓN

**Archivo:** `GUIA-GESTION-RAMAS.md`

Léelo completamente para entender:
- ✅ Objetivo del módulo
- ✅ Arquitectura del sistema
- ✅ Conceptos clave (ramas, HEAD, Detached HEAD)
- ✅ Comandos esenciales

**Tiempo estimado:** 15 minutos de lectura

---

### Paso 2️⃣ : LAB 00 - Ramas y el Puntero HEAD

**Archivo:** `Lab-00-Ramas-HEAD/LABORATORIO-00-RAMAS-HEAD.md`

**Objetivo:**
- Comprender visualmente cómo funcionan las ramas
- Experimentar el movimiento de HEAD
- Dominar el estado Detached HEAD

**Contenido:**
| Fase | Descripción | Duración |
|------|-------------|----------|
| Fase 1 | Preparación del entorno base | 3 min |
| Fase 2 | Flujo de trabajo aislado (Feature Branch) | 8 min |
| Fase 3 | Viajes en el tiempo | 5 min |
| Fase 4 | Detached HEAD y rescate | 9 min |
| **Total** | | **25 min** |

**Pasos principales:**
1. Inicializar proyecto
2. Crear rama feature/boton-compra
3. Hacer 2 commits en feature
4. Switch a main → ver cambios revertirse
5. Switch a feature → cambios reaparecen
6. Entrar en Detached HEAD (checkout hash)
7. Crear commit experimental
8. Rescatar en nueva rama

**Entregable:**
```powershell
git log --all --decorate --oneline --graph
```
Captura de pantalla mostrando 3+ bifurcaciones

**Estado actual:** ✅ COMPLETADO

**Estadísticas realizadas:**
- ✅ Commits: 4
- ✅ Ramas: 3 (main, feature/boton-compra, hotfix/experimento-salvado)
- ✅ Archivos: 3 (index.html, purchase.js, security-fix.js)
- ✅ DAG: Bifurcación clara visible

---

### Paso 3️⃣ : LAB 01 - Operaciones de Ramas

**Archivo:** `Lab-01-Operaciones-Ramas/LABORATORIO-01-OPERACIONES.md` (Por crear)

**Objetivo:**
- Manipulación avanzada de ramas
- Operaciones: crear, deletear, renombrar, listar
- Configuración de tracking
- Búsqueda y filtrado

**Temas a cubrir:**
```
├─ Crear ramas
│  ├─ git branch <nombre>
│  ├─ git switch -c <rama>
│  └─ git checkout -b <rama> (forma antigua)
│
├─ Deletear ramas
│  ├─ git branch -d <rama> (segura)
│  ├─ git branch -D <rama> (fuerza)
│  └─ Casos especiales
│
├─ Renombrar ramas
│  ├─ git branch -m <nuevo-nombre>
│  ├─ git branch -m <viejo> <nuevo>
│  └─ Impacto en tracking
│
├─ Listar y filtrar
│  ├─ git branch
│  ├─ git branch -a
│  ├─ git branch --list <patrón>
│  └─ git for-each-ref
│
└─ Tracking y configuración
   ├─ upstream branches
   ├─ git branch -u <upstream>
   ├─ git branch -vv (ver tracking)
   └─ Configuración automática
```

**Duración estimada:** 25 minutos

**Estado:** ⏳ POR IMPLEMENTAR

---

### Paso 4️⃣ : LAB 02 - Protección de Ramas

**Archivo:** `Lab-02-Proteccion-Ramas/LABORATORIO-02-PROTECCION.md` (Por crear)

**Objetivo:**
- Entender conceptos de protección de ramas
- Implementar restricciones locales
- Buenas prácticas en workflows
- Auditoría de permisos

**Temas a cubrir:**
```
├─ Protección conceptual
│  ├─ Por qué proteger main
│  ├─ Estrategias de branching
│  └─ Control de acceso
│
├─ Simulación local
│  ├─ Prevenir commits directo a main
│  ├─ Forzar workflow Feature Branch
│  └─ Hooks y automatización
│
├─ Buenas prácticas
│  ├─ Convenciones de nombres
│  ├─ Políticas de merging
│  └─ Code review
│
└─ Auditoría
   ├─ git log --follow
   ├─ git blame
   └─ Trazabilidad de cambios
```

**Duración estimada:** 25 minutos

**Estado:** ⏳ POR IMPLEMENTAR

---

## 🎯 Hoja de Control de Progreso

```
LAB 00: Ramas y HEAD
  ✅ Conceptos comprendidos
  ✅ Feature Branch workflow dominado
  ✅ Detached HEAD experimentado
  ✅ Rescate de commits exitoso
  Status: COMPLETADO

LAB 01: Operaciones de Ramas
  ⏳ Por ejecutar
  Status: PENDIENTE

LAB 02: Protección de Ramas
  ⏳ Por ejecutar
  Status: PENDIENTE

TOTAL MODULO 1: 33% (1/3 completado)
```

---

## 🔍 Conceptos Clave por Laboratorio

### LAB 00
| Concepto | Aprendizaje |
|----------|------------|
| **Ramas como punteros** | Ramas = metadata ligera, no copias |
| **HEAD movement** | HEAD se mueve, archivos se sincronizan |
| **Feature Branch Workflow** | Aislamiento perfecto entre features |
| **Detached HEAD** | Estado peligroso pero útil para auditoría |
| **Rescate de commits** | `git switch -c` salva trabajo experimental |

### LAB 01 (Próximo)
| Concepto | Por Aprender |
|----------|------------|
| **CRUD de ramas** | Create, Read, Update, Delete operaciones |
| **Renombrado seguro** | Impacto en tracking y colaboración |
| **Listado avanzado** | Filtros, búsqueda, estado |
| **Tracking automático** | Upstream branches y sincronización |

### LAB 02 (Próximo)
| Concepto | Por Aprender |
|----------|------------|
| **Protección conceptual** | Estrategias y políticas |
| **Restricciones locales** | Pre-commit hooks, reglas |
| **Convenciones profesionales** | Nombres, formato, estándares |
| **Auditoría de cambios** | Rastrear quién cambió qué y cuándo |

---

## 📋 Checklist de Competencias

Al completar el Módulo 1, deberías ser capaz de:

### ✅ Competencias Técnicas
- [ ] Crear ramas sin afectar main
- [ ] Navegar entre ramas (HEAD movement)
- [ ] Entender el impacto en archivos locales
- [ ] Identificar y rescatar commits en Detached HEAD
- [ ] Listar, renombrar y eliminar ramas
- [ ] Configurar tracking de ramas
- [ ] Implementar Feature Branch Workflow
- [ ] Aplicar protecciones de rama
- [ ] Auditar cambios en el historial

### ✅ Competencias Conceptuales
- [ ] Entender ramas como DAG nodes
- [ ] Visualizar HEAD en el contexto del grafo
- [ ] Diferenciar Fast-Forward de 3-Way merge
- [ ] Comprender rebase vs merge
- [ ] Identificar peligros de Detached HEAD
- [ ] Evaluar estrategias de branching

---

## 🔗 Enlaces de Referencia

### Dentro del Módulo
- **Guía Maestra:** [GUIA-GESTION-RAMAS.md](GUIA-GESTION-RAMAS.md)
- **Lab 00:** [LABORATORIO-00-RAMAS-HEAD.md](Lab-00-Ramas-HEAD/LABORATORIO-00-RAMAS-HEAD.md)
- **Lab 01:** [LABORATORIO-01-OPERACIONES.md](Lab-01-Operaciones-Ramas/LABORATORIO-01-OPERACIONES.md) (Próximamente)
- **Lab 02:** [LABORATORIO-02-PROTECCION.md](Lab-02-Proteccion-Ramas/LABORATORIO-02-PROTECCION.md) (Próximamente)

### Otros Módulos de Unidad 3
- **Módulo 2:** [2-Tecnicas-Fusion-Conflictos-Reintegracion](../2-Tecnicas-Fusion-Conflictos-Reintegracion/)
- **Módulo 3:** [3-Historial-Restauracion](../3-Historial-Restauracion/)

---

## ⏱️ Planificación Estimada

| Fase | Lab | Duración | Acumulado |
|------|-----|----------|-----------|
| 1 | Introducción y Guía | 15 min | 15 min |
| 2 | Lab 00: Ramas y HEAD | 25 min | 40 min |
| 3 | Lab 01: Operaciones | 25 min | 65 min |
| 4 | Lab 02: Protección | 25 min | 90 min |
| | **Total Módulo 1** | | **90 min** |

---

## 💾 Guardar Progreso

Para documentar tu progreso:

```powershell
# Cada laboratorio completado
git log --all --decorate --oneline --graph > lab-XX-resultado.txt
screenshot (DAG completo)
```

---

## 🆘 Solución de Problemas

### Problema: "detached HEAD"
```
Solución: git switch -c <nueva-rama>
```

### Problema: Rama no se ve
```
Solución: git branch -a (incluye locales y remotas)
```

### Problema: No puedo borrar rama
```
Solución: git branch -D (fuerza eliminación)
         Asegúrate de no estar en esa rama
```

### Problema: Commits perdidos
```
Solución: git reflog
         Recupera commits incluso después de borrar ramas
```

---

## 📞 Contacto y Soporte

- **Preguntas sobre concepto:** Revisar GUIA-GESTION-RAMAS.md
- **Pasos de laboratorio:** Ver archivo LABORATORIO-XX específico
- **Validación:** Usar comandos de verificación al final de cada fase

---

**Última actualización:** 2026-05-26  
**Estado general:** 33% Completado (1 de 3 laboratorios)  
**Próximo paso:** Ejecutar LAB 01 - Operaciones de Ramas
