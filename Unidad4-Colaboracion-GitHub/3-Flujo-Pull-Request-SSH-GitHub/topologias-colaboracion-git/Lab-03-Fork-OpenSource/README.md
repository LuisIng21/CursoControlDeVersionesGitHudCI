# Lab 03 - Fork: Flujo Open Source (Forking Workflow)

## 🎯 Objetivo
Practicar el modelo de bifurcación (fork) usado en proyectos open source donde no tienes permisos de escritura directa.

## 📋 Procedimiento

### Paso 1: Bifurcar el Repositorio

1. Localiza un repositorio objetivo (ej. `octocat/Spoon-Knife` o repositorio del docente)
2. Haz clic en **Fork** (esquina superior derecha)
3. Confirma la bifurcación
4. Se crea una copia exacta en tu cuenta

### Paso 2: Clonar tu Fork Localmente

```bash
# IMPORTANTE: Clona TU fork, no el original
git clone git@github.com:tu_usuario/Spoon-Knife.git
cd Spoon-Knife
```

### Paso 3: Configurar Upstream

Para mantener sincronizado con el proyecto original:

```bash
# Agregar referencia al repositorio original
git remote add upstream git@github.com:octocat/Spoon-Knife.git

# Verificar remotes
git remote -v
```

**Salida esperada:**
```
origin    git@github.com:tu_usuario/Spoon-Knife.git (fetch)
origin    git@github.com:tu_usuario/Spoon-Knife.git (push)
upstream  git@github.com:octocat/Spoon-Knife.git (fetch)
upstream  git@github.com:octocat/Spoon-Knife.git (push)
```

### Paso 4: Sincronizar con el Original

Antes de trabajar, descarga cambios del repositorio original:

```bash
git pull upstream main
```

### Paso 5: Trabajar en una Rama Feature

```bash
# Crear rama aislada
git switch -c feat/mi-aporte

# Hacer cambios
echo "Mi contribución" > contribution.md
git add contribution.md
git commit -m "Agregar contribución al proyecto"

# Subir a TU fork
git push -u origin feat/mi-aporte
```

### Paso 6: Enviar Pull Request al Repositorio Original

1. En GitHub, ve a tu fork
2. Haz clic en **Pull Requests > New Pull Request**
3. **IMPORTANTE:** Asegúrate que el PR apunte a:
   - **Base:** `octocat/Spoon-Knife` (main)
   - **Compare:** `tu_usuario/Spoon-Knife` (feat/mi-aporte)
4. Describe tu contribución
5. Crea el PR

### Paso 7: Esperar Revisión

- El mantenedor del proyecto revisará tu código
- Puede pedir cambios
- Si lo aprueba, fusionará tu PR

**Si solicita cambios:**
```bash
# Vuelves a tu rama feature
git switch feat/mi-aporte

# Haces los ajustes
# Commiteas
git add .
git commit -m "Ajustes según revisión"

# Subes los cambios (se actualizan automáticamente en el PR)
git push origin feat/mi-aporte
```

---

## 🔄 Flujo Completo (Visual)

```
┌─────────────────────────────────┐
│  Repositorio Original (upstream)│
│   octocat/Spoon-Knife          │
└──────────────┬──────────────────┘
               │
               │ Fork
               ▼
┌─────────────────────────────────┐
│  Tu Fork (origin)               │
│  tu_usuario/Spoon-Knife         │
└──────────────┬──────────────────┘
               │
               │ Clone
               ▼
┌─────────────────────────────────┐
│  Tu Máquina Local               │
│  feat/mi-aporte                 │
└─────────────────────────────────┘
               │
               │ Push
               ▼
┌─────────────────────────────────┐
│  Tu Fork (remoto)               │
│  origin/feat/mi-aporte          │
└──────────────┬──────────────────┘
               │
               │ Pull Request
               ▼
┌─────────────────────────────────┐
│  Repositorio Original           │
│  Merge a main (si aprobado)     │
└─────────────────────────────────┘
```

---

## ✅ Checklist de Completitud

- [ ] Repositorio bifurcado exitosamente
- [ ] Clonado usando SSH desde TU fork
- [ ] Remote upstream configurado
- [ ] `git remote -v` muestra origin y upstream
- [ ] `git pull upstream main` ejecutado
- [ ] Rama feature creada y comprometida
- [ ] Cambios subidos a tu fork
- [ ] PR enviado al repositorio original
- [ ] PR tiene descripción clara

---

## 💡 Diferencias: Fork vs Clone

| Aspecto | Fork | Clone |
|--------|------|-------|
| **Dónde** | En GitHub (tu cuenta) | En tu máquina |
| **Permisos** | Tienes control total | Depende de los repositorios |
| **Uso** | Open source, sin acceso directo | Desarrollo colaborativo directo |
| **Link** | Mantiene referencia al original | Referencia remota (upstream) |

---

## 📚 Referencias
- [GitHub Forking a Repository](https://docs.github.com/en/get-started/quickstart/fork-a-repo)
- [Syncing a Fork](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/working-with-forks/syncing-a-fork)
- [Pro Git - Contributing to a Project](https://git-scm.com/book/en/v2/GitHub-Contributing-to-a-Project)
