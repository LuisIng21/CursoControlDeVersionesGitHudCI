# Lab 02 - Flujo Corporativo (Shared Repository) y Conflictos

## 🎯 Objetivo
Practicar el modelo de repositorio compartido donde múltiples desarrolladores tienen acceso directo, incluyendo resolución de merge conflicts.

## 👥 Requisitos
- 2 desarrolladores (Dev A y Dev B)
- Ambos con acceso SSH configurado (Lab 01)
- Cuentas de GitHub disponibles

---

## 📋 Procedimiento

### Fase 1: Configuración Inicial

**Dev A:**
1. Crea repositorio público `proyecto-corporativo` en GitHub
2. Inicializa con README.md
3. Va a Settings > Collaborators
4. Invita a Dev B

**Dev B:**
- Acepta la invitación en email de GitHub
- Clona el repositorio:
```bash
git clone git@github.com:devA/proyecto-corporativo.git
cd proyecto-corporativo
```

### Fase 2: Simulación de Merge Conflict

**Dev A - Realiza cambio:**
```bash
# Edita README.md - línea específica
echo "Versión 1.0 del proyecto" > README.md
git add README.md
git commit -m "Actualizar versión a 1.0"
git push origin main
```

**Dev B - Sin actualizar, realiza cambio en la MISMA línea:**
```bash
echo "Versión 2.0 del proyecto" > README.md
git add README.md
git commit -m "Actualizar versión a 2.0"
git push origin main
```

**Resultado esperado: ERROR de push rechazado**

**Dev B - Resuelve el conflicto:**
```bash
git pull origin main
```

**Verá marcadores de conflicto en README.md:**
```
<<<<<<< HEAD
Versión 2.0 del proyecto
=======
Versión 1.0 del proyecto
>>>>>>> abc123
```

**Solución - Elimina marcadores y elige/combina:**
```markdown
Versión 2.0 del proyecto (mejorada desde 1.0)
```

```bash
git add README.md
git commit -m "Resolver conflicto: fusionar versiones"
git push origin main
```

### Fase 3: Pull Requests Cruzados

**Ambos desarrolladores - Crear rama feature:**
```bash
git switch -c feat/menu-principal
echo "Menú principal" > menu.js
git add menu.js
git commit -m "Agregar menú principal"
git push -u origin feat/menu-principal
```

**En GitHub - Abrir PR:**
1. Pull Requests > New Pull Request
2. Compara feat/menu-principal con main
3. Crea el PR

**Code Review - El compañero:**
1. Revisa en "Files changed"
2. Deja comentarios
3. Solicita cambios si es necesario

**Autor - Realiza ajustes:**
```bash
# Realizar cambios en la rama feature
git add .
git commit -m "Ajustes según code review"
git push  # Sin -u, ya existe
```

**Fusión - Tras aprobación:**
- Haz clic en "Merge Pull Request" en GitHub

---

## ✅ Checklist de Completitud

- [ ] Repositorio creado y compartido
- [ ] Dev B clonó con SSH
- [ ] Merge conflict simulado
- [ ] Conflicto resuelto manualmente
- [ ] Cambios fusionados correctamente
- [ ] PR abierto por ambos
- [ ] Code review realizado
- [ ] PR fusionado en main

---

## 💡 Conceptos Clave

| Concepto | Descripción |
|----------|------------|
| **Merge Conflict** | Ocurre cuando dos commits modifican la misma línea |
| **Staging** | `git add` prepara cambios para commit |
| **Upstream** | La rama remota (origin/main) |
| **Code Review** | Proceso de auditoría de cambios antes de fusionar |

---

## 📚 Referencias
- [GitHub Collaborators](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-github-user-account/managing-access-to-your-personal-repositories/inviting-collaborators-to-a-personal-repository)
- [Resolving Merge Conflicts](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts)
