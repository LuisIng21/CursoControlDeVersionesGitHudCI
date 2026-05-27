# 📑 ÍNDICE Y RESUMEN: Técnicas de Fusión, Conflictos y Reintegración

**Unidad:** 3 - Ramas, Fusiones y Conflictos  
**Módulo:** 2 - Técnicas de Fusión, Conflictos y Reintegración  
**Fecha Completada:** 26/05/2026  
**Estado:** ✅ SERIE DE 4 LABS COMPLETADA

---

## 📚 Estructura del Módulo

```
2-Tecnicas-Fusion-Conflictos-Reintegracion/
├── GUIA-TECNICAS-FUSION.md ........................ Guía maestra (1300+ líneas)
├── INDICE-RESUMEN.md ............................. Este archivo
│
├── LABORATORIO-00-FASTFORWARD.md ................. Lab: Fusión lineal
├── LABORATORIO-01-3WAY-MERGE.md .................. Lab: Fusión con divergencia
├── LABORATORIO-02-CONFLICTOS.md .................. Lab: Resolver conflictos
├── LABORATORIO-03-REBASE.md ...................... Lab: Limpiar historial
├── LABORATORIO-04-STASH-RESTORE.md .............. Lab: Recuperación forense
│
└── laboratorios-practicos/ ........................ Directorios de ejecución
    ├── lab00-fastforward/
    ├── lab01-3way-merge/
    ├── lab02-conflictos/
    ├── lab03-rebase/
    └── lab04-stash-restore/
```

---

## 🎯 Objetivos de la Unidad

✅ Entender Fast-Forward vs 3-Way Merge  
✅ Resolver conflictos manualmente  
✅ Usar rebase para limpiar historial  
✅ Guardar/recuperar trabajo con stash  
✅ Deshacer cambios con restore  
✅ Visualizar DAG completo  

---

## 📊 Panorama de Laboratorios

| Lab | Tema | Duración | Entregable |
|-----|------|----------|-----------|
| 00 | Fast-Forward Merge | 15 min | DAG lineal sin bifurcaciones |
| 01 | 3-Way Merge | 20 min | DAG con "burbuja" (barra-diagonal) |
| 02 | Resolución de Conflictos | 25 min | Archivo resuelto + commit merge |
| 03 | Rebase Local | 25 min | Historial lineal después de rebase |
| 04 | Stash + Restore | 20 min | Screenshots de recuperación |

**Total:** ~125 minutos de práctica

---

## 🔀 Conceptos Clave por Lab

### Lab 00: Fast-Forward
```
main ───●──────────────────────────
        │
        └─ feature/login ──────●
                              /
                    (merge)  ←────→
                             │
                        Línea recta
```

**Clave:** Cuando feature no tiene conflictos, main simplemente se mueve (fast-forward).

### Lab 01: 3-Way Merge
```
                feature/dashboard ───●──────●
                                           /
main ───●──────●───────────────────────●  ← Merge commit
       /         /                    │
     init     style            Crea "burbuja"
```

**Clave:** Cuando hay divergencia, Git crea un commit de fusión que tiene 2 padres.

### Lab 02: Conflictos
```
Git no puede decidir automáticamente
↓
Marcadores: <<<<<<< HEAD, =======, >>>>>>>
↓
Resolución manual o CLI
↓
git add + git commit
```

**Clave:** Conflicto ocurre cuando editan exactamente las mismas líneas.

### Lab 03: Rebase
```
ANTES:
feature ────●──────●──────●
             /
main ───────●─────────────

DESPUÉS:
feature ────────────────────●──────●──────●
                            /
main ───────────────────────●
```

**Clave:** Rebase reaplica tus commits sobre una nueva base (limpio pero solo local).

### Lab 04: Stash + Restore
```
git stash push     → Guardar trabajo incompleto
git stash pop      → Recuperar trabajo
git restore file   → Deshacer cambios
git rm --cached    → Eliminar fuga de datos
```

**Clave:** Herramientas de salvamento para situaciones urgentes.

---

## 🚀 Cómo Usar Esta Unidad

### 1. Lectura Preparatoria
```
1. Leer GUIA-TECNICAS-FUSION.md (visión general)
2. Leer INDICE-RESUMEN.md (este archivo)
```

### 2. Ejecutar Labs Secuencialmente
```
Lab 00 → Lab 01 → Lab 02 → Lab 03 → Lab 04
```

### 3. Capturar Screenshots de Validación
```
Después de cada lab, ejecutar:
git log --all --oneline --graph
```

### 4. Crear Carpetas de Prueba
```
Los directorios se crean automáticamente en laboratorios-practicos/
```

---

## 📋 Comandos Git Cubiertos

### Branching
```powershell
git switch -c nombre              # Crear y cambiar rama
git branch                        # Listar ramas
git branch -d nombre              # Eliminar rama
```

### Merging
```powershell
git merge rama                    # Merge (puede ser FF o 3-way)
git log --graph --oneline --all   # Visualizar DAG
```

### Conflictos
```powershell
git status                        # Ver conflictos
git checkout --ours archivo       # Mantener nuestra versión
git checkout --theirs archivo     # Mantener versión entrante
git add archivo + git commit      # Marcar resuelto
```

### Rebase
```powershell
git rebase main                   # Rebase local
git rebase --continue             # Continuar después de conflicto
git rebase --abort                # Cancelar rebase
```

### Stash
```powershell
git stash push -m "msg"           # Guardar trabajo
git stash list                    # Ver stashes
git stash pop                     # Recuperar y eliminar
git stash apply                   # Recuperar sin eliminar
```

### Restore
```powershell
git restore archivo               # Deshacer cambios locales
git restore --source=commit archivo  # Restaurar a commit específico
git rm --cached archivo           # Eliminar de tracking
```

---

## 🔍 Validación por Laboratorio

### Lab 00: Fast-Forward ✅
```powershell
git log --oneline --graph
# Resultado: Línea vertical perfecta (no hay |)
```

### Lab 01: 3-Way Merge ✅
```powershell
git log --oneline --graph
# Resultado: Intersección |\  o /|
```

### Lab 02: Conflictos Resueltos ✅
```powershell
git log --oneline
# Resultado: Merge commit creado
git show HEAD  # Mostrar merge commit
```

### Lab 03: Rebase Exitoso ✅
```powershell
git log --oneline --graph
# Resultado: Línea recta sin bifurcaciones
```

### Lab 04: Stash + Restore ✅
```powershell
git stash list
git log --oneline
# Mostrar uso de stash y cambios restaurados
```

---

## 📸 Screenshots Requeridos

| Lab | Archivo | Comando |
|-----|---------|---------|
| 00 | lab00-fastforward-dag.png | `git log --all --oneline --graph` |
| 01 | lab01-3way-merge-dag.png | `git log --all --oneline --graph` |
| 02 | lab02-conflicto-resuelto.png | VS Code con resolución |
| 03 | lab03-rebase-historial-limpio.png | `git log --all --oneline --graph` |
| 04 | lab04-stash-recuperacion.png | `git stash list` + `git log` |

---

## 💡 Lecciones Clave

### 1. Fast-Forward es Limpio
Cuando es posible, Git prefiere simplemente mover el puntero.

### 2. 3-Way Merge es Seguro
Crea un commit de fusión cuando hay divergencia (preserva ambas líneas).

### 3. Conflictos Son Normales
No es error; es una característica de control de versiones.

### 4. Rebase es Limpieza Local
Excelente para ramas feature no publicadas.

### 5. Regla de Oro: Nunca Rebase Público
Si otros ya descargaron la rama, rebase causa caos.

### 6. Stash Salva Emergencias
Cuando necesitas cambiar de rama urgentemente.

### 7. DAG Visualiza Todo
`git log --graph` es tu mejor amigo.

---

## 🎓 Matriz de Competencia

| Competencia | Lab | Validación |
|-------------|-----|-----------|
| Crear ramas feature | 00, 01, 02, 03 | `git branch -v` |
| Mergear sin conflictos | 00, 01 | Fast-Forward exitoso |
| Resolver conflictos | 02 | Archivo sin marcadores |
| Rebase local | 03 | DAG lineal |
| Stash + recuperación | 04 | Trabajo recuperado |
| Visualizar DAG | Todos | `git log --graph` claro |

---

## 🚨 Advertencias Críticas

```
⚠️ NUNCA hagas rebase en ramas públicas
⚠️ NUNCA hagas push --force sin consultar equipo
⚠️ NUNCA ignores conflictos durante rebase
⚠️ NO borres stashes sin revisar su contenido primero
⚠️ NO hagas git rm --cached sin .gitignore después
```

---

## ✅ Checklist de Competencia

- [ ] Entiendo diferencia entre Fast-Forward y 3-Way Merge
- [ ] Puedo crear ramas feature sin miedo
- [ ] Resuelvo conflictos manualmente sin pánico
- [ ] Sé cuándo y cuándo NO usar rebase
- [ ] Uso stash para emergencias
- [ ] Visualizo DAG con confianza
- [ ] Entiendo regla de oro de rebase

Si marcaste todos ✅, **dominas Técnicas de Fusión, Conflictos y Reintegración**.

---

## 📝 Estadísticas de la Unidad

| Métrica | Cantidad |
|---------|----------|
| **Laboratorios** | 5 (00-04) |
| **Guías Totales** | 6 |
| **Líneas de Documentación** | 2000+ |
| **Kilobytes** | ~90 KB |
| **Comandos Git** | 25+ |
| **Conceptos** | 20+ |
| **Duración Total** | ~2 horas |
| **Screenshots** | 5 entregables |

---

## 🎬 Flujo de Trabajo Recomendado

```
DÍA 1: Labs 00-01 (Fast-Forward + 3-Way)
  └─ Duración: 35 minutos

DÍA 2: Lab 02 (Conflictos)
  └─ Duración: 25 minutos

DÍA 3: Lab 03 (Rebase)
  └─ Duración: 25 minutos

DÍA 4: Lab 04 (Stash + Restore)
  └─ Duración: 20 minutos

TOTAL: 4 días, 2 horas de práctica
```

---

## 🔗 Navegación

**Comenzar:** [GUIA-TECNICAS-FUSION.md](GUIA-TECNICAS-FUSION.md)

**Lab 00:** [LABORATORIO-00-FASTFORWARD.md](LABORATORIO-00-FASTFORWARD.md)  
**Lab 01:** [LABORATORIO-01-3WAY-MERGE.md](LABORATORIO-01-3WAY-MERGE.md)  
**Lab 02:** [LABORATORIO-02-CONFLICTOS.md](LABORATORIO-02-CONFLICTOS.md)  
**Lab 03:** [LABORATORIO-03-REBASE.md](LABORATORIO-03-REBASE.md)  
**Lab 04:** [LABORATORIO-04-STASH-RESTORE.md](LABORATORIO-04-STASH-RESTORE.md)  

---

## 🏆 Logros al Completar

✅ Certificado de competencia en Git Merging  
✅ Capacidad de resolver conflictos en equipo  
✅ Dominio de rebase local para limpieza  
✅ Salvamento de trabajo con stash  
✅ Recuperación forense con restore  
✅ Visualización confiada del DAG  

---

## 🎉 ¿Qué Viene Después?

1. **Unidad 1:** Gestión de Ramas
2. **Unidad 3:** Historial y Restauración
3. **Unidad 4:** Colaboración con GitHub
4. **Temas Avanzados:** Pull Requests, Code Review, GitHub Actions

---

**Módulo Completo:** ✅

**Creado:** 26/05/2026  
**Versión:** 1.0  
**Estado:** LISTO PARA USAR

---

**¡Felicidades por completar la Unidad 2!**

Dominas **Técnicas de Fusión, Conflictos y Reintegración en Git.**

**Continúa con Unidad 1: Gestión de Ramas →**
