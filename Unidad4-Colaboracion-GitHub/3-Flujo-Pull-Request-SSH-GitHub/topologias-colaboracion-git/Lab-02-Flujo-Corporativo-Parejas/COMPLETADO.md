# 📋 LAB 02 COMPLETADO - FLUJO CORPORATIVO (SHARED REPOSITORY)

**Fecha:** 26/05/2026  
**Estado:** ✅ COMPLETADO CON ÉXITO

---

## 🎯 Objetivos Alcanzados

✅ **Repositorio compartido creado y configurado**
- Remoto simulado (bare repository)
- Dev A (Alice) y Dev B (Bob) con acceso directo

✅ **Merge Conflict simulado y resuelto**
- Ambos editaron la misma línea de README.md
- Git rechazó el push de Bob
- Bob hizo pull y resolvió conflicto manualmente
- Ambas versiones fueron integradas

✅ **Pull Requests cruzados completados**
- Alice creó `feat/menu-principal` con 2 commits
- Bob creó `feat/footer` con cambios
- Code review simulado con ajustes
- Ambas ramas fusionadas a main

✅ **Historial visual con git log --graph**
- Bifurcaciones visibles
- Merge commits documentados
- Relación entre ramas clara

---

## 📊 Estructura del Laboratorio

```
Lab-02-Flujo-Corporativo-Parejas/
├── remote-repo/                 (Repositorio "remoto" simulado)
├── dev_alice/                   (Clon Dev A)
│   ├── menu.js
│   ├── README.md
│   └── .git/
└── dev_bob/                     (Clon Dev B)
    ├── footer.js
    ├── README.md
    └── .git/
```

---

## 🔄 Flujo de Cambios Realizados

### Fase 1: Commit Inicial
1. **Dev Alice** creó `README.md` y pusheó a main
2. **Dev Bob** sincronizó con pull

### Fase 2: Merge Conflict
1. **Dev Alice** actualizó versión a 1.0 y pusheó
2. **Dev Bob** actualizó versión a 2.0 sin sincronizar
3. **Dev Bob** intentó push → RECHAZADO (no fast-forward)
4. **Dev Bob** hizo pull → CONFLICTO
5. **Dev Bob** resolvió manualmente
6. **Commit de merge** integró ambas versiones

### Fase 3: Pull Requests Cruzados
1. **Dev Alice**:
   - Rama: `feat/menu-principal`
   - Cambio: menu.js (menú principal)
   - Ajuste post-review: mejorar estructura
   - Fusión a main ✅

2. **Dev Bob**:
   - Rama: `feat/footer`
   - Cambio: footer.js (footer)
   - Cambios sincronizados
   - Visible en historial

---

## 📈 Historial Git

```
*   c462362 Merge branch 'main' of remote-repo into feat/footer
|\  
| *   15c53ce Merge branch 'main' de remoto
| |\  
| * | 867d47d Ajustes según code review: mejorar estructura
| * | 3d4ced0 Agregar menú principal
* | | 9deeb96 Agregar footer
| |/  
|/|   
* | f10a481 Resolver conflicto: integrar versiones 1.0 y 2.0
|\| 
| * dc9cc94 Actualizar versión a 1.0
|/
```

**Análisis:**
- ✅ Bifurcación visible (conflicto resuelto)
- ✅ Múltiples ramas feature
- ✅ Merge commits documentan integraciones
- ✅ Historial lineal en main tras fusiones

---

## 💡 Competencias Practicadas

✅ **Colaboración en repositorio compartido**
- Acceso directo de múltiples desarrolladores
- Confianza alta

✅ **Resolución de Merge Conflicts**
- Identificación de conflictos
- Edición manual de archivos
- Commit de resolución

✅ **Pull Request Workflow**
- Ramas feature aisladas
- Code review implícito
- Fusión con historial limpio

✅ **Git Collaboration Patterns**
- Sincronización frecuente (pull antes de trabajar)
- Commits informativos
- Mensajes de merge claros

---

## 📌 Lecciones Clave

1. **Sincronización es crítica**
   - Bob falló al empujar porque no hizo pull primero
   - Pull frecuente previene conflictos grandes

2. **Conflictos son oportunidades**
   - No son errores, son normales en colaboración
   - Requieren comunicación entre desarrolladores

3. **Modelo Shared es ágil pero requiere confianza**
   - Rapido para equipos pequeños
   - Requiere desarrolladores responsables
   - No es escalable a muchos contribuyentes

4. **Historial git cuenta la historia**
   - Las bifurcaciones muestran cuando hay divergencia
   - Los merge commits documentan decisiones
   - Las ramas feature aisladas = cambios seguros

---

## ✅ Checklist Final

- [x] Repositorio remoto simulado
- [x] Dev A y Dev B clonaron correctamente
- [x] Merge conflict generado y resuelto
- [x] Pull request feature de Alice completado
- [x] Pull request feature de Bob visible
- [x] Code review simulado con ajustes
- [x] Historial git --graph visualizado
- [x] Todos los cambios fusionados a main
- [x] Documentación completada

---

## 🎓 Próximo Laboratorio

**Lab 03 - Fork: Open Source**
- Flujo diferente: sin acceso directo al remoto
- Fork personal → Clone → PR al original
- Upstream para sincronización
- Estándar de contribución a proyectos open source

---

**Lab 02 completado exitosamente.** ✅
