# Lab 05 - Modelos de Colaboración Comparados

## 🎯 Objetivo
Comparar prácticamente los modelos Shared Repository (corporativo) vs Forking Workflow (open source) y determinar cuál aplicar según el contexto.

## 📋 Estructura del Lab

Este laboratorio integra conceptos de Lab 02 (Shared), Lab 03 (Fork) y te pide elegir el modelo correcto.

---

## Parte 1: Recreación de Ambos Modelos

### Modelo 1: Shared Repository (Lab 02)
```bash
# Dev A crea y comparte
# Dev B es colaborador directo
# Ambos pushean a main
# Menos proceso, más confianza
```

**Ventajas:**
- ✅ Comunicación directa
- ✅ Menos pasos administrativos
- ✅ Rápido para equipos pequeños

**Desventajas:**
- ❌ Riesgo de pushear código incompleto
- ❌ Menos auditoría
- ❌ Cambios pueden afectar main directamente

### Modelo 2: Forking Workflow (Lab 03)
```bash
# Cada usuario tiene su fork
# Los cambios van mediante PR
# Mantenedor revisa antes de fusionar
# Más proceso, más control
```

**Ventajas:**
- ✅ Control total sobre main
- ✅ Auditoría de todos los cambios
- ✅ Escalable a muchos contribuyentes

**Desventajas:**
- ❌ Más pasos (fork, PR, review)
- ❌ Más lento
- ❌ Requiere roles claramente definidos

---

## Parte 2: Matriz de Decisión

Responde estas preguntas para elegir el modelo:

| Pregunta | Respuesta | Modelo Sugerido |
|----------|-----------|-----------------|
| ¿Conozco personalmente al compañero? | Sí | Shared |
| ¿Es un desconocido en internet? | Sí | Forking |
| ¿Es código crítico de producción? | Sí | Forking |
| ¿Necesita revisión antes de fusionar? | Sí | Forking |
| ¿El equipo es muy pequeño (<5)? | Sí | Shared |
| ¿El proyecto es personal del otro? | Sí | Forking |
| ¿Trabajan en la misma empresa? | Sí | Shared |

---

## Parte 3: Escenarios de Decisión

### Escenario A: Un Compañero de Clase
**Contexto:** Tu compañero de clase quiere que lo ayudes a mejorar su proyecto personal de JavaScript.

**Pregunta:** ¿Forking o Shared?

**Respuesta esperada:** **Forking**

**Justificación:**
- Es su proyecto personal (control total)
- No eres mantenedor
- El flujo fork > branch > PR respeta su autoridad
- Si fusiona, es decisión suya

---

### Escenario B: Desarrollador Interno de Empresa
**Contexto:** Trabajas con 3 colegas en un repositorio corporativo compartido.

**Pregunta:** ¿Forking o Shared?

**Respuesta esperada:** **Shared (o ambos con restricciones)**

**Justificación:**
- Confían en ti (empleado de la empresa)
- Equipo pequeño
- Comunicación directa posible
- Velocidad importante

---

### Escenario C: Contribuir a Linux Kernel
**Contexto:** Quieres enviar un patch al kernel de Linux.

**Pregunta:** ¿Forking o Shared?

**Respuesta esperada:** **Forking**

**Justificación:**
- No tienes acceso directo
- Proyecto enorme con muchos contribuyentes
- Requiere auditoría rigurosa
- Modelo estándar de open source

---

## Parte 4: Conclusión Analítica (Entregable)

**Escribe un documento respondiendo:**

1. **¿Qué modelo utilizarías si un compañero te pide ayuda para modificar su proyecto personal?**

2. **¿De qué dependería esa decisión?**
   - Nivel de confianza en el compañero
   - Naturaleza del proyecto (personal vs compartido)
   - Grado de auditoría requerido
   - Preferencias del compañero

3. **Análisis Comparativo:**
   - ¿Cuándo priorizar velocidad (Shared)?
   - ¿Cuándo priorizar control (Forking)?
   - ¿Hay casos donde ambos son válidos?

4. **Ejemplo Práctico:**
   - Describe un escenario real de tu vida profesional
   - Explica qué modelo aplicarías
   - Justifica la elección

---

## ✅ Checklist de Completitud

**Parte 1: Recreación de Modelos**
- [ ] Shared Repository creado y funcional (Lab 02)
- [ ] Forking Workflow completado (Lab 03)
- [ ] Ambos modelos testeados

**Parte 2: Matriz de Decisión**
- [ ] Completada correctamente
- [ ] Justificaciones documentadas

**Parte 3: Escenarios**
- [ ] Escenario A analizado
- [ ] Escenario B analizado
- [ ] Escenario C analizado

**Parte 4: Conclusión**
- [ ] Documento escrito (500-800 palabras)
- [ ] Argumentación técnica clara
- [ ] Ejemplo práctico incluido

---

## 💡 Preguntas de Reflexión

1. ¿Por qué Git no fuerza un único modelo de colaboración?
2. ¿Cuál modelo es más seguro? ¿Por qué?
3. ¿Cuál modelo es más rápido? ¿Cuál es el trade-off?
4. ¿Pueden coexistir ambos modelos en una empresa?
5. ¿Cómo evolucionó Git para soportar ambos?

---

## 📚 Referencias
- [GitHub: Forking vs Cloning](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [Atlassian: Git Workflows](https://www.atlassian.com/git/tutorials/comparing-workflows)
- [Pro Git: Distributed Git](https://git-scm.com/book/en/v2/Git-Branching-Branching-Workflows)
