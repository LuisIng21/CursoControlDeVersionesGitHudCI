# Lab 06 - Rebase Hell: El Peligro de Reescribir la Historia

## ⚠️ ADVERTENCIA CRÍTICA

Este laboratorio demuestra por qué `git push --force` es **extremadamente peligroso** en repositorios compartidos. 

**REGLA DE ORO:** Nunca ejecutes `git push --force` en ramas públicas o compartidas.

---

## 🎯 Objetivo

Experimentar las consecuencias catastróficas de alterar el historial público mediante rebase interactivo seguido de push --force, para entender por qué esto está vetado en ambientes corporativos.

---

## 📋 Preparación

### Paso 1: Crear Repositorio y Clonar Dos Veces

```bash
# En GitHub, crea "lab-rebase-hell" e inicializa con README.md

# En tu máquina
mkdir Lab-06-Rebase-Hell
cd Lab-06-Rebase-Hell

# Clona dos veces
git clone git@github.com:tu_usuario/lab-rebase-hell.git dev_alice
git clone git@github.com:tu_usuario/lab-rebase-hell.git dev_bob
```

**Estructura resultante:**
```
Lab-06-Rebase-Hell/
├── dev_alice/
└── dev_bob/
```

---

## Parte 1: Sincronización Base

### Dev Alice - Crear Commit Inicial
```bash
cd dev_alice

# Crear app.js
cat > app.js << 'EOF'
console.log('Sistema Base');
EOF

git add app.js
git commit -m "Commit inicial: app.js"
git push origin main
```

### Dev Bob - Descargar para Sincronización
```bash
cd ../dev_bob
git pull origin main

# Ambos tienen ahora el mismo historial
```

---

## Parte 2: El Rebase Interactivo (El Desastre)

### Dev Alice - Agregar Dos Commits

```bash
cd ../dev_alice

# Módulo A
echo "console.log('Módulo A');" >> app.js
git add app.js
git commit -m "Agregar Módulo A"

# Módulo B
echo "console.log('Módulo B');" >> app.js
git add app.js
git commit -m "Agregar Módulo B"

# Empujar a GitHub
git push origin main
```

**Historial actual:**
```
abc0000 - Commit inicial: app.js
def1111 - Agregar Módulo A
ghi2222 - Agregar Módulo B ← HEAD
```

### Dev Bob - Descargar y Trabajar Localmente

```bash
cd ../dev_bob

git pull origin main
# Ahora tiene Módulo A y B

# Crear Módulo C LOCALMENTE sin empujar
echo "console.log('Módulo C');" >> app.js
git add app.js
git commit -m "Agregar Módulo C"

# ⚠️ IMPORTANTE: NO HACER PUSH TODAVÍA
```

**Historial de Bob (local):**
```
abc0000 - Commit inicial: app.js
def1111 - Agregar Módulo A
ghi2222 - Agregar Módulo B
jkl3333 - Agregar Módulo C ← HEAD (local, no en GitHub)
```

### Dev Alice - Alterar el Historial Público

```bash
cd ../dev_alice

# Ver los últimos 2 commits
git log --oneline -2
# Output:
# def1111 Agregar Módulo A
# ghi2222 Agregar Módulo B

# Rebase interactivo: UNIFICAR (squash) dos commits
git rebase -i HEAD~2
```

**Aparece editor interactivo:**
```
pick def1111 Agregar Módulo A
pick ghi2222 Agregar Módulo B
```

**CAMBIA a:**
```
pick def1111 Agregar Módulo A
squash ghi2222 Agregar Módulo B
```

Guarda y cierra. Git unificará los commits en uno solo.

**Nuevo historial de Alice (local):**
```
abc0000 - Commit inicial: app.js
nop4444 - Agregar Módulo A + B (squashed) ← HEAD
```

⚠️ **Observa que los hashes SHA-1 cambiaron.**

### Dev Alice - Fuerza la Sobreescritura (EL ACTO PELIGROSO)

```bash
# Este comando REESCRIBE el historial en GitHub
git push --force origin main
```

**GitHub ahora tiene:**
```
abc0000 - Commit inicial: app.js
nop4444 - Agregar Módulo A + B (squashed) ← origin/main
```

---

## Parte 3: El Caos

### Dev Bob - Intenta Empujar

```bash
cd ../dev_bob

git push origin main
```

**Error:**
```
! [rejected]        main -> main (non-fast-forward)
error: failed to push some refs to 'git@github.com:...'
```

Git rechaza porque:
1. El historial remoto diverge del local
2. Alice eliminó los commits que Bob tiene

### Dev Bob - Configurar para Merge Commit Explícito

```bash
# Decir a Git que cree un merge commit al hacer pull
git config pull.rebase false

git pull origin main
```

**Resultado:** Git crea un **merge commit** para documentar el problema.

---

## Parte 4: Visualizar el Caos

### Dev Bob - Ver la Bifurcación

```bash
cd ../dev_bob

git log --oneline --graph --all
```

**Output esperado (aproximado):**
```
*   abc5555 Merge remote-tracking branch 'origin/main' into main
|\
| * nop4444 Agregar Módulo A + B (squashed)
* | jkl3333 Agregar Módulo C
|/
* abc0000 Commit inicial: app.js
```

**OBSERVA:**
- **Línea bifurcada:** La historia se divide en dos ramas
- **Commits duplicados:** Módulo A y B existen en DOS versiones (una squashed, una original)
- **Merge commit:** Git fue forzado a crear un merge para reconciliar

---

## Parte 5: Análisis Técnico

### ¿Por qué el `--force` fue necesario para Alice?

Git rechazaría un push normal porque:
```
Alice quiere: abc0000 → nop4444
GitHub tiene: abc0000 → def1111 → ghi2222
```

Es un **non-fast-forward**. Sin `--force`, Git protege el historial.

### ¿Por qué el `--force` está vetado en equipos?

Porque:
1. **Bob ya tiene los commits antiguos** en su máquina
2. **El merge commit es caótico** y produce bugs
3. **La auditoría se daña** (aparecen commits fantasma)
4. **Sincronización imposible** para equipos grandes

### Hashes Criptográficos (SHA-1)

```
Original:
ghi2222 = SHA1(contenido + metadata + padre_anterior)

Después del squash:
nop4444 = SHA1(contenido_combinado + metadata + padre_anterior)
```

Aunque el contenido lógico es similar, el hash es completamente diferente. Esto crea divergencia temporal.

### ¿Cuándo debió Alice hacer el squash?

**ANTES de empujar a GitHub:**

```bash
# ✅ CORRECTO
git rebase -i HEAD~2         # Local, no publicado
git push origin main         # Push normal

# ❌ INCORRECTO
git push origin main         # Publicar primero
git rebase -i HEAD~2         # Luego alterar
git push --force origin main # Fuerza caos
```

---

## ✅ Checklist de Completitud

**Fase 1: Preparación**
- [ ] Repositorio "lab-rebase-hell" creado
- [ ] Clonado dos veces (dev_alice, dev_bob)

**Fase 2: Sincronización**
- [ ] app.js inicial en dev_alice
- [ ] Commit inicial pusheado
- [ ] dev_bob sincronizado

**Fase 3: Rebase**
- [ ] Módulos A y B agregados por Alice
- [ ] Módulo C agregado por Bob (sin push)
- [ ] Rebase interactivo ejecutado (squash A+B)
- [ ] `git push --force` ejecutado ⚠️

**Fase 4: Caos**
- [ ] Push de Bob rechazado
- [ ] Pull con merge commit realizado
- [ ] `git log --graph` muestra bifurcación

**Fase 5: Documentación**
- [ ] Captura de pantalla de `git log --graph` guardada
- [ ] Documento PDF completado

---

## 📋 Entregable: Documento Ejecutivo (PDF)

### Secciones Requeridas

#### 1. Portada
- Nombre del laboratorio
- Tu nombre
- Fecha
- "Lab 06 - Rebase Hell"

#### 2. Resumen Ejecutivo (1 párrafo)
- Qué fue el problema
- Por qué ocurrió
- Consecuencias

#### 3. ¿Por qué `--force` fue necesario para Alice?
Explica técnicamente:
- El conflicto de fast-forward
- Por qué Git rechazaría sin --force
- El papel del historial público

#### 4. ¿Por qué `--force` está vetado en ambientes corporativos?
Analiza:
- Impacto en otros desarrolladores
- Daño a la auditoría
- Problemas de reproducibilidad
- Consecuencias en branches largos

#### 5. El papel de los hashes SHA-1
Describe:
- Cómo cambian los hashes tras rebase
- Por qué Bob experimenta divergencia
- La relación entre hash y contenido

#### 6. ¿En qué momento debió Alice hacer el squash?
Define:
- Diferencia entre cambios locales vs públicos
- Estrategia correcta (squash antes de empujar)
- Cómo evitar este problema

#### 7. Conclusiones y Recomendaciones
- Mejores prácticas
- Cuándo rebase es seguro (solo local)
- Alternativas a --force (push a rama nueva)

#### 8. Evidencia Gráfica
- Captura de pantalla de `git log --oneline --graph --all`
- Anotaciones explicativas

---

## 💡 Reflexiones Finales

1. **¿Cómo evitar esto?**
   - Rebase SOLO en ramas no publicadas
   - Usa merge para cambios públicos
   - Comunica con tu equipo

2. **¿Cuándo es seguro el rebase?**
   ```bash
   # ✅ SEGURO - Tu rama, no compartida
   git rebase origin/main
   git push -u origin mi-rama
   
   # ❌ PELIGROSO - Main compartida
   git rebase -i origin/main  # en main
   git push --force origin main
   ```

3. **¿Qué alternativa existe?**
   - Merge commits (preservan historia)
   - Revert commits (no reescriben)
   - New branches (evitan conflictos)

---

## 📚 Referencias
- [Pro Git - Rewriting History](https://git-scm.com/book/en/v2/Git-Tools-Rewriting-History)
- [GitHub: About Git Rebase](https://docs.github.com/en/get-started/using-git/about-git-rebase)
- [Atlassian: Merging vs Rebasing](https://www.atlassian.com/git/tutorials/merging-vs-rebasing)
