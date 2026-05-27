# Lab 04 - Shared Repository: Resolución Profunda de Conflictos

## 🎯 Objetivo
Profundizar en escenarios complejos de resolución de merge conflicts en un repositorio compartido corporativo.

## 👥 Requisitos
- 2 desarrolladores (Dev A y Dev B)
- Repositorio compartido (ver Lab 02)
- SSH configurado

---

## 📋 Escenarios de Conflicto Avanzado

### Escenario 1: Conflicto Multinivel

**Preparación:**
```bash
# Ambos clonan y sincrizan
git clone git@github.com:devA/proyecto-corporativo.git
cd proyecto-corporativo
```

**Dev A - Modifica archivo `config.js`:**
```bash
cat > config.js << 'EOF'
const API_URL = "https://api.v1.com";
const TIMEOUT = 5000;
const RETRIES = 3;
EOF

git add config.js
git commit -m "Actualizar configuración API"
git push origin main
```

**Dev B - Sin actualizar, modifica LÍNEAS DIFERENTES:**
```bash
cat > config.js << 'EOF'
const API_URL = "https://api.v2.com";
const TIMEOUT = 10000;
const RETRIES = 5;
EOF

git add config.js
git commit -m "Aumentar timeout y retries"
git push origin main
```

**Error esperado:** Push rechazado

**Dev B - Descarga cambios:**
```bash
git pull origin main
```

**Conflicto en config.js:**
```javascript
<<<<<<< HEAD
const API_URL = "https://api.v2.com";
const TIMEOUT = 10000;
const RETRIES = 5;
=======
const API_URL = "https://api.v1.com";
const TIMEOUT = 5000;
const RETRIES = 3;
>>>>>>> abc123
```

**Resolución consciente:**
```javascript
// Consenso: v2 con timeouts robustos
const API_URL = "https://api.v2.com";
const TIMEOUT = 10000;  // Valor de Dev B
const RETRIES = 5;      // Valor de Dev B
```

```bash
git add config.js
git commit -m "Resolver conflicto: priorizar configuración robusta (v2)"
git push origin main
```

### Escenario 2: Conflicto en Múltiples Archivos

**Dev A - Modifica dos archivos:**
```bash
echo "Versión A" > version.txt
echo "[Funcionalidad A]" > features.txt
git add version.txt features.txt
git commit -m "Agregar funcionalidades A"
git push origin main
```

**Dev B - Modifica los mismos dos archivos:**
```bash
echo "Versión B" > version.txt
echo "[Funcionalidad B]" >> features.txt
git add version.txt features.txt
git commit -m "Agregar funcionalidades B"
git push origin main
```

**Dev B - Resuelve:**
```bash
git pull origin main
# Conflictos en AMBOS archivos
```

**Editar ambos archivos:**
```bash
# version.txt - elige una o combina
# features.txt - integra ambas funcionalidades

git add version.txt features.txt
git commit -m "Resolver conflictos: integrar características A y B"
git push origin main
```

### Escenario 3: Abort y Reintentar

Si un conflicto es demasiado complejo:

```bash
# Cancelar el pull
git merge --abort

# O cancelar el rebase
git rebase --abort

# Luego intentar de nuevo
git pull origin main
```

---

## 🛠️ Herramientas de Resolución

### Opción 1: Merge Tool Integrado
```bash
# Ver qué merge tools están disponibles
git mergetool --help

# Usar VS Code (si tienes la integración)
git config merge.tool vscode
git mergetool
```

### Opción 2: Estrategias de Merge
```bash
# Preferir tus cambios
git merge -X ours origin/main

# Preferir cambios remotos
git merge -X theirs origin/main

# ADVERTENCIA: Estas estrategias pueden perder datos
```

---

## 📊 Herramienta Visual: git diff

```bash
# Ver diferencias antes de resolver
git diff

# Ver solo conflictos
git diff --name-only --diff-filter=U

# Ver conflictos específico
git diff <archivo>
```

---

## ✅ Checklist de Completitud

- [ ] Escenario 1: Conflictos multinivel resueltos
- [ ] Escenario 2: Conflictos en múltiples archivos integrados
- [ ] Escenario 3: Abort y reintentos realizados
- [ ] Todos los cambios empujados a main
- [ ] Historial consistente entre Dev A y Dev B

---

## 💡 Mejores Prácticas

1. **Sincroniza frecuentemente:** `git pull` antes de empezar a trabajar
2. **Comunicación:** Habla con tu equipo sobre cambios en archivos críticos
3. **Revisa antes de resolver:** Lee AMBAS versiones completamente
4. **Prueba tras resolver:** Algunos conflictos pueden romper la lógica
5. **Commits descriptivos:** Documenta QUÉ se resolvió

---

## 📚 Referencias
- [Git Merge Strategies](https://git-scm.com/docs/git-merge#Documentation)
- [Resolving Merge Conflicts - Deep Dive](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts)
