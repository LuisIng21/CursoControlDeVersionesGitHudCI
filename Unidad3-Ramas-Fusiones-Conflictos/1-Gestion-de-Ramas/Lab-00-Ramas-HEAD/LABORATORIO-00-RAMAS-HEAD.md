# 🚀 LABORATORIO 00: Ramas y el Puntero HEAD (Concepto Visual)

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Laboratorio:** 00  
**Módulo:** 1 - Gestión de Ramas y el Puntero HEAD  
**Duración:** 20-25 minutos  
**Nivel:** Básico  
**Prerequisito:** GUIA-GESTION-RAMAS.md - Conceptos clave

---

## 🎯 Objetivo

Comprender visualmente cómo funcionan las ramas, cómo HEAD se mueve entre ellas, y experimentar el impacto físico en los archivos locales.

**Concepto Visual:**
```
Inicio:
main ──●─ (HEAD) → [index.html]

Crear feature/boton-compra:
main ──●
       │
       └─ feature/boton-compra (igual que main)

Después de commits:
main ──●
       │
       └─ feature/boton-compra ──●──● (HEAD aquí)

Viaje al pasado (switch main):
main ──● (HEAD aquí) ← archivos se reviertan
       │
       └─ feature/boton-compra ──●──●

Detached HEAD (checkout hash):
main ──●
       │
       └─ feature/boton-compra ──●──● 
                                  │
                          HEAD ──●(Sin rama)  ← PELIGROSO
```

---

## 📋 Pasos de Ejecución

### FASE 1: Preparación del Entorno Base (Main)

**Objetivo:** Establecer el punto de anclaje histórico inicial del proyecto.

#### PASO 1.1: Inicialización del Proyecto

```powershell
# 1. Crear el directorio y acceder a él
mkdir lab00-ramas-head
cd lab00-ramas-head

# 2. Inicializar el repositorio Git
git init
git config user.name "Estudiante Git"
git config user.email "estudiante@curso.com"
```

**Resultado esperado:**
```
Initialized empty Git repository in C:\...\lab00-ramas-head\.git/
```

**Árbol de trabajo:**
```
lab00-ramas-head/
├─ .git/              (Motor de Git - oculto)
└─ (vacío)
```

#### PASO 1.2: Primer Commit y Validación

```powershell
# 3. Crear archivo base
"<h1>Hola Mundo</h1>" | Out-File index.html

# 4. Agregar al Staging Area
git add index.html

# 5. Crear el primer commit
git commit -m "feat: commit inicial del proyecto"
```

**Resultado esperado:**
```
[main (root-commit) a1b2c3d] feat: commit inicial del proyecto
 1 file changed, 0 insertions(+)
 create mode 100644 index.html
```

**Interpretación técnica:**
- Se creó la rama `main` automáticamente
- HEAD apunta a `main`
- `main` apunta al commit `a1b2c3d`
- Tu árbol de trabajo contiene `index.html`

**Verificar:**
```powershell
git log --oneline
# Output: a1b2c3d feat: commit inicial del proyecto

git branch
# Output: * main
```

---

### FASE 2: El Flujo de Trabajo Aislado (Feature Branch)

**Objetivo:** Crear una rama paralela para nueva funcionalidad sin afectar main.

#### PASO 2.1: Crear una Línea de Tiempo Paralela

```powershell
# 6. Crear la rama para la nueva característica
git branch feature/boton-compra
```

**Resultado esperado:**
```
(sin output - solo crea la rama)
```

**Interpretación:**
- Se creó un puntero `feature/boton-compra` apuntando al mismo commit que main
- **HEAD NO se movió** (sigue apuntando a main)
- Esta es una operación muy ligera (41 bytes)

**Verificar el archivo .git/HEAD (no cambió):**
```powershell
cat .git/HEAD
# Output: ref: refs/heads/main
```

#### PASO 2.2: El Cambio de Contexto (Switch)

```powershell
# 7. Mover HEAD a la nueva rama
git switch feature/boton-compra
```

**Resultado esperado:**
```
Switched to branch 'feature/boton-compra'
```

**Verificar que HEAD se movió:**
```powershell
git branch
# Output:   main
#         * feature/boton-compra

cat .git/HEAD
# Output: ref: refs/heads/feature/boton-compra
```

#### PASO 2.3: Programar y Guardar en la Nueva Rama

```powershell
# 8. Modificar index.html
"<button>Comprar</button>" | Add-Content index.html

# 9. Ver cambios
cat index.html

# 10. Agregar y hacer commit
git add index.html
git commit -m "feat: agregar botón de compra"
```

**Resultado esperado:**
```
[feature/boton-compra 1a2b3c4] feat: agregar botón de compra
 1 file changed, 1 insertion(+)
```

**Contenido actual de index.html:**
```html
<h1>Hola Mundo</h1>
<button>Comprar</button>
```

#### PASO 2.4: Segundo Commit en Feature

```powershell
# 11. Crear archivo de servicios
@"
// API de compra
const PurchaseAPI = {
    buy: (itemId) => {
        console.log('Comprando item:', itemId);
    }
};
"@ | Out-File purchase.js

# 12. Commit
git add purchase.js
git commit -m "feat: servicio de compra"
```

**Resultado esperado:**
```
[feature/boton-compra def2c1b] feat: servicio de compra
 1 file changed, 0 insertions(+)
 create mode 100644 purchase.js
```

**Historial actual:**
```powershell
git log --oneline
# Output: 
# def2c1b feat: servicio de compra
# 1a2b3c4 feat: agregar botón de compra
# a1b2c3d feat: commit inicial del proyecto
```

---

### FASE 3: Viajes en el Tiempo y la "Magia" del Editor

**Objetivo:** Experimentar cómo Git sincroniza automáticamente los archivos locales.

#### PASO 3.1: Regresar a la Rama Principal (Viaje al Pasado)

**⚠️ IMPORTANTE:** Mantén tu editor abierto y visible. Verás los cambios en tiempo real.

```powershell
# 13. Retornar a main
git switch main
```

**Resultado esperado:**
```
Switched to branch 'main'
```

**Lo que sucede en tu árbol de trabajo:**
- `purchase.js` desaparece (no existe en main)
- `index.html` se revierte a su estado original (sin botón)

**Verificar:**
```powershell
cat index.html
# Output: <h1>Hola Mundo</h1>
# (El <button> desapareció)

ls
# Output: index.html
# (purchase.js no aparece)

git log --oneline
# Output: a1b2c3d feat: commit inicial del proyecto
# (Solo ve 1 commit en main)
```

#### PASO 3.2: Volver al Futuro

```powershell
# 14. Retornar a la rama de característica
git switch feature/boton-compra
```

**Resultado esperado:**
```
Switched to branch 'feature/boton-compra'
```

**Lo que sucede:**
- El botón reaparece en `index.html`
- `purchase.js` reaparece

**Verificar:**
```powershell
cat index.html
# Output: <h1>Hola Mundo</h1>
#         <button>Comprar</button>

ls
# Output: index.html, purchase.js

git log --oneline
# Output: 
# def2c1b feat: servicio de compra
# 1a2b3c4 feat: agregar botón de compra
# a1b2c3d feat: commit inicial del proyecto
```

**Interpretación:** Has demostrado el aislamiento perfecto del Feature Branch Workflow. Los archivos se sincronizan automáticamente.

---

### FASE 4: Auditoría y el Peligro del "Detached HEAD"

**Objetivo:** Experimentar el estado Detached HEAD y aprender a rescatar trabajo experimental.

#### PASO 4.1: Obtener el Hash e Ingresar a Detached HEAD

```powershell
# 15. Ver el historial completo
git log --oneline --all
# Output:
# def2c1b feat: servicio de compra
# 1a2b3c4 feat: agregar botón de compra
# a1b2c3d feat: commit inicial del proyecto

# 16. Saltar directamente al primer commit (usando su hash)
# Reemplaza 'a1b2c3d' con el hash real de tu primer commit
git checkout a1b2c3d
```

**Resultado esperado:**
```
Note: switching to 'a1b2c3d'.

You are in 'detached HEAD' state. You can look around, make experimental
changes and commit them, and you can discard any commits you make in this
state without impacting any branches by switching back to a branch.

If you want to create a new branch to retain commits you create, you may
do so (now or later) by using -b with the switch command again. Example:

  git switch -c <new-branch-name>

HEAD is now at a1b2c3d feat: commit inicial del proyecto
```

**Verificar el archivo .git/HEAD (Cambió):**
```powershell
cat .git/HEAD
# Output: a1b2c3d (Hash directo, no referencia a rama)

git status
# Output: HEAD detached at a1b2c3d
```

**Verificar archivos locales (Regresaron al pasado):**
```powershell
ls
# Output: index.html
# (purchase.js desapareció, botón también)

cat index.html
# Output: <h1>Hola Mundo</h1>
```

**¿Qué significa estar en DETACHED HEAD?**

| Aspecto | Normal | Detached HEAD |
|--------|--------|---------------|
| **HEAD apunta a** | Una rama | Un commit directo |
| **Puedo hacer commits?** | Sí, se anclan a la rama | Sí, pero sin rama padre |
| **Si cambio de rama** | Commits se preservan | Commits se pierden (GC) |
| **Caso de uso** | Desarrollo normal | Auditoría, investigación |

#### PASO 4.2: Operación de Rescate

**Simulemos que descubrimos un hotfix urgente aquí y queremos guardarlo.**

```powershell
# 17. Crear un archivo experimental
@"
// Hotfix experimental de seguridad
function validateEmail(email) {
    return email.includes('@');
}
"@ | Out-File security-fix.js

# 18. Agregar y hacer commit (en estado Detached)
git add security-fix.js
git commit -m "hotfix: validador de email experimental"
```

**Resultado esperado:**
```
[detached HEAD 9z8y7x6] hotfix: validador de email experimental
 1 file changed, 0 insertions(+)
 create mode 100644 security-fix.js
```

**⚠️ PELIGRO:** Este commit está "huérfano". Si cambias de rama ahora, se perderá.

**Verificar:**
```powershell
git log --oneline
# Output:
# 9z8y7x6 hotfix: validador de email experimental
# a1b2c3d feat: commit inicial del proyecto
```

#### PASO 4.3: Rescate Exitoso

```powershell
# 19. SOLUCIÓN: Crear una rama que salve nuestro estado actual
git switch -c hotfix/experimento-salvado
```

**Resultado esperado:**
```
Switched to a new branch 'hotfix/experimento-salvado'
```

**Verificar que el commit está salvado:**
```powershell
git branch
# Output:   feature/boton-compra
#         * hotfix/experimento-salvado
#           main

git log --oneline
# Output:
# 9z8y7x6 hotfix: validador de email experimental
# a1b2c3d feat: commit inicial del proyecto
```

---

## 📊 Visualización Final del DAG

```powershell
git log --all --decorate --oneline --graph
```

**Resultado esperado:**
```
* 9z8y7x6 (HEAD -> hotfix/experimento-salvado) hotfix: validador de email experimental
| * def2c1b (feature/boton-compra) feat: servicio de compra
| * 1a2b3c4 feat: agregar botón de compra
|/
* a1b2c3d (main) feat: commit inicial del proyecto
```

**Interpretación:**
- ✅ 3 ramas visibles: main, feature/boton-compra, hotfix/experimento-salvado
- ✅ HEAD apunta a hotfix/experimento-salvado
- ✅ Aislamiento visual perfecto

---

## 📸 Entregable del Laboratorio

**Captura de pantalla requerida:**

```powershell
git log --all --decorate --oneline --graph
```

La salida debe mostrar claramente:
1. ✅ 3 bifurcaciones: main, feature/boton-compra, hotfix/experimento-salvado
2. ✅ Puntero HEAD en una de las ramas
3. ✅ Commits anidados correctamente
4. ✅ Diferentes líneas de desarrollo aisladas

---

## 🎓 Conclusiones

Al completar este laboratorio, habrás:

✅ Trasladado el modelo mental de grafos a la CLI  
✅ Comprendido cómo las ramas aíslan el desarrollo  
✅ Experimentado el movimiento físico de HEAD  
✅ Dominado el estado Detached HEAD  
✅ Aprendido a rescatar trabajo experimental  

**Próximo paso:** Lab 01 - Operaciones avanzadas de ramas
