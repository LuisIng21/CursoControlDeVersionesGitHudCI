# 📚 GUÍA COMPLETA: Gestión de Ramas y el Puntero HEAD

**Unidad:** 3 - Técnicas de Fusión, Conflictos y Reintegración  
**Módulo:** 1 - Gestión de Ramas y el Puntero HEAD  
**Nivel:** Básico-Intermedio  
**Duración Total:** 60-75 minutos (3 laboratorios)

---

## 🎯 Objetivos del Módulo

Al completar este módulo, dominarás:

1. **Modelo mental de grafos aplicado a Git**
   - Comprender commits como nodos inmutables
   - Las ramas como punteros ligeros movibles
   - HEAD como tu "estación actual" en el historial

2. **Bifurcación y aislamiento**
   - Crear ramas feature sin afectar main
   - Navegar entre contextos sin perder trabajo
   - Mantener historiales separados para diferentes features

3. **Viajes en el tiempo**
   - Movimiento físico de HEAD sobre el historial
   - Impacto en el árbol de trabajo (archivos locales)
   - Sincronización automática de Git

4. **Estados críticos**
   - Detached HEAD: peligros y beneficios
   - Auditoría de código en commits históricos
   - Rescate de trabajo experimental

5. **Operaciones avanzadas**
   - Renombrar, eliminar, listar ramas
   - Protección de ramas principales
   - Tracking y configuración de ramas

---

## 🏗️ Arquitectura del Módulo

```
Módulo 1: Gestión de Ramas
│
├─ Lab 00: Ramas y HEAD (Concepto Visual)
│  ├─ Fase 1: Preparación del entorno base
│  ├─ Fase 2: Feature branch workflow
│  ├─ Fase 3: Viajes en el tiempo
│  └─ Fase 4: Detached HEAD
│
├─ Lab 01: Operaciones de Ramas (Manipulación)
│  ├─ Crear y deletear ramas
│  ├─ Renombrar ramas
│  ├─ Listar y filtrar ramas
│  └─ Configuración de tracking
│
└─ Lab 02: Protección de Ramas (Seguridad)
   ├─ Conceptos de protección
   ├─ Simulación de restricciones locales
   ├─ Buenas prácticas
   └─ Auditoría de permisos
```

---

## 📊 Conceptos Clave

### 1. **Ramas como Punteros Ligeros**

Una rama NO es una copia completa del código. Es simplemente un puntero a un commit específico.

```
HEAD → main → Commit #3 (último commit en main)
     \
      \→ feature/login → Commit #4 (último commit en feature)
```

**Ventaja:** Crear una rama cuesta casi nada (solo 41 bytes de metadata)

### 2. **HEAD: Tu Posición en el Historial**

HEAD es un archivo especial que indica dónde estás trabajando:

- **Normal:** `HEAD → refs/heads/main → Commit #3`
- **Detached:** `HEAD → Commit #2` (sin rama intermedia)

```powershell
# Ver dónde apunta HEAD
cat .git/HEAD
# Output: ref: refs/heads/main

# Ver el contenido del archivo HEAD cuando está en Detached
cat .git/HEAD
# Output: a1b2c3d4e5f6... (hash directo)
```

### 3. **Sincronización Automática de Archivos**

Cuando mueves HEAD, Git sincroniza automáticamente tu árbol de trabajo:

```powershell
# Archivo en main
cat index.html
# Output: <h1>Hola Mundo</h1>

git switch feature/login
# Git reescribe automáticamente los archivos

cat index.html
# Output: <h1>Hola Mundo</h1>
#         <button>Ingresar</button>
```

### 4. **Detached HEAD: El Estado Peligroso**

Cuando estás en Detached HEAD y haces commits, NO están vinculados a ninguna rama.

```powershell
git checkout a1b2c3d  # Saltar a un commit específico
# Resultado: You are in 'detached HEAD' state

git commit -m "Hotfix experimental"
# Este commit está "huérfano"

git switch main
# El commit experimental se pierde (Garbage Collector lo elimina)
```

**Solución:** Crear una rama para salvarlo:
```powershell
git switch -c hotfix/salvado
# Ahora el commit está atado a una rama permanente
```

---

## 🔧 Comandos Esenciales

| Comando | Uso | Ejemplo |
|---------|-----|---------|
| `git branch <nombre>` | Crear rama | `git branch feature/login` |
| `git branch -d <rama>` | Eliminar rama | `git branch -d feature/login` |
| `git branch -m <nuevo>` | Renombrar rama | `git branch -m main production` |
| `git branch -a` | Listar todas las ramas | `git branch -a` |
| `git switch <rama>` | Cambiar de rama | `git switch feature/login` |
| `git switch -c <rama>` | Crear y cambiar | `git switch -c feature/nueva` |
| `git checkout <hash>` | Entrar en Detached HEAD | `git checkout a1b2c3d` |
| `git log --all --graph --oneline` | Ver DAG completo | Ver histórico con bifurcaciones |

---

## 📋 Requisitos Previos

- Git instalado y configurado
- Experiencia básica con línea de comandos
- Conceptos: commit, staging area
- Editor de texto (VS Code, Notepad++, etc.)

---

## ✅ Validación del Módulo

Para certificar el dominio, ejecuta:

```powershell
# Paso 1: Ver el DAG completo
git log --all --decorate --oneline --graph

# Paso 2: Verificar estado de HEAD
git status

# Paso 3: Listar todas las ramas
git branch -a

# Paso 4: Ver archivo .git/HEAD
cat .git/HEAD
```

**Entregables:** Capturas de pantalla de cada laboratorio mostrando:
- ✅ DAG con 3+ ramas
- ✅ Cambios en archivos locales al cambiar de rama
- ✅ Detached HEAD state
- ✅ Rescate exitoso de rama
