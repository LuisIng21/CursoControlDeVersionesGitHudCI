# 🚀 GUÍA MAESTRA: Laboratorios Integrados de Colaboración Git

**Objetivo:** Dominar las arquitecturas de repositorios remotos, protocolos de seguridad corporativos y flujos de trabajo en equipos profesionales.

---

## 📋 Tabla de Contenidos
1. [Paso 0: Preparación del Entorno](#paso-0-preparación-del-entorno)
2. [Paso 1: Autenticación SSH (Lab 01)](#paso-1-autenticación-de-grado-corporativo-lab-01)
3. [Paso 2: Flujo Corporativo (Lab 02, 04, 05)](#paso-2-flujo-corporativo-shared-repository-lab-02-04-y-05)
4. [Paso 3: Flujo Open Source (Lab 03, 05)](#paso-3-flujo-open-source-forking-workflow-lab-03-y-05)
5. [Paso 4: Rebase Hell (Lab 06)](#paso-4-el-peligro-de-reescribir-la-historia-lab-06---rebase-hell)
6. [Entregables Finales](#entregables-finales)

---

## Paso 0: Preparación del Entorno

Este es el directorio maestro donde se organizan todas las prácticas. Ya se encuentra ubicado en:

```
topologias-colaboracion-git/
├── Lab-01-Autenticacion-SSH/
├── Lab-02-Flujo-Corporativo-Parejas/
├── Lab-03-Fork-OpenSource/
├── Lab-04-Shared-Conflicts/
├── Lab-05-Modelos-Comparados/
└── Lab-06-Rebase-Hell/
```

**Dentro de este directorio, debe navegar y crear los repositorios según cada laboratorio.**

---

## Paso 1: Autenticación de Grado Corporativo (Lab 01)

### ⚠️ Requisito Crítico
Queda **estrictamente prohibido** utilizar HTTPS para interactuar con GitHub. Debe utilizar **criptografía asimétrica SSH**.

### Tareas

#### 1. Generar el par de claves
En la terminal, ejecute:

```bash
ssh-keygen -t ed25519 -C "su_correo@ejemplo.com"
```

**Explicación:**
- `-t ed25519`: Usa el algoritmo EdDSA (más seguro y moderno que RSA)
- `-C`: Comentario para identificar la clave

#### 2. Configuración por defecto
Presione **ENTER** en las tres preguntas para:
- Dejar la ruta por defecto: `~/.ssh/id_ed25519`
- No asignar contraseña adicional a la clave privada

#### 3. Copiar la llave pública
Ejecute:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copie **TODO** el texto resultante. 

⚠️ **ADVERTENCIA:** Nunca comparta la llave privada (la que NO tiene extensión `.pub`).

#### 4. Vincular con GitHub
1. Vaya a [GitHub Settings](https://github.com/settings/keys)
2. Haga clic en **New SSH key**
3. Pegue el contenido de `id_ed25519.pub`
4. Asigne un título descriptivo (ej. "Mi Laptop - Curso Git")
5. Guarde la configuración

#### 5. Prueba de conexión
Ejecute:

```bash
ssh -T git@github.com
```

**Resultado esperado:**
```
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

### 📝 Registro de Completitud
- [ ] Clave SSH generada
- [ ] Clave pública agregada a GitHub
- [ ] Conexión SSH verificada

---

## Paso 2: Flujo Corporativo (Shared Repository) y Conflictos (Lab 02, 04 y 05)

### 🎯 Contexto
Este modelo asume **confianza alta**, donde los desarrolladores tienen permisos de escritura directos en un único repositorio central. 

**Esta práctica requiere trabajo en parejas:**
- **Desarrollador 1** (Dev A)
- **Desarrollador 2** (Dev B)

### Tareas

#### 1. Creación del repositorio (Dev A)
1. En GitHub, cree un repositorio público llamado `proyecto-corporativo` (o `lab04-parejas`)
2. Inicialícelo con un archivo `README.md`
3. Copie la URL SSH del repositorio

#### 2. Gestión de accesos (Dev A)
1. Vaya a **Settings > Collaborators**
2. Invite a **Dev B** usando su nombre de usuario de GitHub
3. **CRÍTICO:** Dev B debe aceptar la invitación antes de intentar clonar

#### 3. Clonación (Ambos)
Ambos desarrolladores clonan usando SSH:

```bash
git clone git@github.com:usuario/proyecto-corporativo.git
cd proyecto-corporativo
```

#### 4. Simulación de Colisión (Merge Conflict)

**Escenario:** Ambos editan la misma línea simultáneamente.

**Dev A - Primer cambio:**
```bash
# Edita README.md - línea específica
# Por ejemplo: "Versión 1.0 del proyecto"
git add README.md
git commit -m "Actualizar versión a 1.0"
git push origin main
```

**Dev B - Sin descargar cambios:**
```bash
# Edita la MISMA línea en README.md
# Por ejemplo: "Versión 2.0 del proyecto"
git add README.md
git commit -m "Actualizar versión a 2.0"
git push origin main
```

**Resultado esperado:** 
```
error: failed to push some refs to 'git@github.com:...'
hint: Updates were rejected because the remote contains work that you do not have locally
```

**Dev B - Descargando cambios:**
```bash
git pull origin main
```

**Resultado:** Merge conflict explícito en README.md

#### 5. Resolución del Conflicto (Dev B)
Abra `README.md` en su editor. Verá algo como:

```markdown
<<<<<<< HEAD
Versión 2.0 del proyecto
=======
Versión 1.0 del proyecto
>>>>>>> abc123def
```

**Procedimiento:**
1. Analice ambas versiones
2. Elija UNA o combine ambas
3. **Elimine completamente** los marcadores:
   - `<<<<<<< HEAD`
   - `=======`
   - `>>>>>>>`

Ejemplo del resultado consensuado:

```markdown
Versión 2.0 del proyecto (mejorada desde 1.0)
```

4. Empaquete la solución:

```bash
git add README.md
git commit -m "Resolver conflicto: fusionar versiones 1.0 y 2.0"
git push origin main
```

#### 6. Pull Requests Cruzados y Code Review

**Ambos desarrolladores:**

```bash
# Crear rama aislada para nueva funcionalidad
git switch -c feat/menu-principal

# Hacer cambios y commits
echo "Menú principal" > menu.js
git add menu.js
git commit -m "Agregar menú principal"

# Vincular rama con la nube
git push -u origin feat/menu-principal
```

**En GitHub:**
1. Abra **Pull Requests**
2. Haga clic en **New Pull Request**
3. Compare `feat/menu-principal` con `main`
4. Cree el PR

**Code Review:**
1. El compañero revisa la pestaña **Files changed**
2. Hace comentarios y solicita cambios
3. El autor realiza ajustes localmente:

```bash
# En la rama feature
git add .
git push  # Sin -u, ya existe upstream
```

4. Los cambios se actualizan automáticamente en el PR
5. Tras aprobación, hace clic en **Merge Pull Request**

### 📝 Registro de Completitud
- [ ] Repositorio creado y compartido
- [ ] Ambos desarrolladores clonaron con SSH
- [ ] Merge conflict simulado y resuelto
- [ ] PR abierto y fusionado

---

## Paso 3: Flujo Open Source (Forking Workflow) (Lab 03 y 05)

### 🎯 Contexto
Este modelo se aplica cuando **NO tiene permisos de escritura** sobre el repositorio original. Es el estándar en proyectos open source.

### Tareas

#### 1. Bifurcación (Fork)
1. Localice el repositorio objetivo (ej. `Spoon-Knife` de GitHub o el del docente)
2. Haga clic en el botón **Fork** (esquina superior derecha)
3. Esto crea una copia exacta en su cuenta personal

#### 2. Clonación local
Clone la URL SSH de **su propia copia** (no del original):

```bash
git clone git@github.com:suusuario/Spoon-Knife.git
cd Spoon-Knife
```

#### 3. Enlace Upstream
Para mantener sincronizada su copia con el original, cree un puente de solo lectura:

```bash
git remote add upstream git@github.com:octocat/Spoon-Knife.git

# Verificar remotes
git remote -v
```

**Resultado esperado:**
```
origin    git@github.com:suusuario/Spoon-Knife.git (fetch)
origin    git@github.com:suusuario/Spoon-Knife.git (push)
upstream  git@github.com:octocat/Spoon-Knife.git (fetch)
upstream  git@github.com:octocat/Spoon-Knife.git (push)
```

#### 4. Sincronización
Antes de enviar código, descargue las novedades del repositorio original:

```bash
git pull upstream main
```

Esto trae cambios del upstream e inyecta automáticamente en su rama local.

#### 5. Envío de PR Cruzado
1. Crear rama aislada:

```bash
git switch -c feat/mi-aporte
# Hacer cambios...
git add .
git commit -m "Mi contribución al proyecto"
git push -u origin feat/mi-aporte
```

2. En GitHub, abra un PR desde `feat/mi-aporte` de **su fork** hacia `main` del **repositorio original**
3. El mantenedor del proyecto revisa y aprueba (o pide cambios)
4. Tras fusión, su código está en el repositorio original

### 📝 Registro de Completitud
- [ ] Repositorio bifurcado (fork)
- [ ] Clonado localmente con SSH
- [ ] Remote upstream configurado
- [ ] PR enviado al repositorio original

---

## Paso 4: El Peligro de Reescribir la Historia (Lab 06 - Rebase Hell)

### ⚠️ Contexto Crítico
Este laboratorio simula el rol de **dos desarrolladores** experimentando las consecuencias catastróficas de alterar el historial público.

**REGLA DE ORO:** Nunca ejecute `git push --force` en ramas compartidas. Causa caos en equipos.

### Tareas

#### 1. Preparación
Cree un repositorio `lab-rebase-hell` en GitHub. Clone dos veces en su máquina local:

```bash
# Desde directorio Lab-06-Rebase-Hell
git clone git@github.com:suusuario/lab-rebase-hell.git dev_alice
git clone git@github.com:suusuario/lab-rebase-hell.git dev_bob
```

Estructura resultante:
```
Lab-06-Rebase-Hell/
├── dev_alice/
└── dev_bob/
```

#### 2. Sincronización Base
**Desde `dev_alice`:**
```bash
cd dev_alice
echo "Código inicial" > app.js
git add app.js
git commit -m "Commit inicial: app.js"
git push origin main
```

**Desde `dev_bob`:**
```bash
cd ../dev_bob
git pull origin main
# Ambos ahora tienen el mismo historial
```

#### 3. El Rebase Interactivo

**Dev Alice - Agregar dos commits:**
```bash
cd ../dev_alice
echo "console.log('Módulo A')" >> app.js
git add app.js
git commit -m "Agregar Módulo A"

echo "console.log('Módulo B')" >> app.js
git add app.js
git commit -m "Agregar Módulo B"

git push origin main
```

**Dev Bob - Descargar y trabajar localmente (sin push):**
```bash
cd ../dev_bob
git pull origin main
# Ahora dev_bob tiene Módulo A y B

echo "console.log('Módulo C')" >> app.js
git add app.js
git commit -m "Agregar Módulo C (trabajo local)"
# ⚠️ IMPORTANTE: NO hacer push aún
```

**Dev Alice - Reescribir la historia:**
```bash
cd ../dev_alice
# Unificar los últimos 2 commits
git rebase -i HEAD~2
```

**En el editor interactivo que aparece:**
```
pick abc1234 Agregar Módulo A
squash def5678 Agregar Módulo B  # Cambiar "pick" por "squash"
```

Guarde y cierre el editor. Git unifica los commits.

**Dev Alice - Forzar sobreescritura (PROHIBIDO en equipos reales):**
```bash
git push --force origin main
# ⚠️ ESTO REESCRIBE EL HISTORIAL PÚBLICO
```

#### 4. Análisis del Caos

**Dev Bob - Intentar subir trabajo:**
```bash
cd ../dev_bob
git push origin main
```

**Error esperado:**
```
error: failed to push some refs to 'git@github.com:...'
hint: Updates were rejected because you pushed to the remote without the latest commits
```

**Dev Bob - Configurar Git para crear merge commit explícito:**
```bash
git config pull.rebase false
git pull origin main
```

**Resultado:** Merge commit visible que documenta el conflicto de historial.

**Dev Bob - Visualizar el caos:**
```bash
git log --oneline --graph --all
```

**Output esperado (aproximado):**
```
*   commit123 Merge remote-tracking branch 'origin/main' into main
|\
| * commit456 Módulo A + B (squashed)
* | commit789 Módulo C
|/
* commit000 Commit inicial: app.js
```

⚠️ **OBSERVACIÓN:** Note la **bifurcación** y **duplicación** de commits. La línea de tiempo se divide en dos ramas, mostrando visualmente el problema.

### 📝 Registro de Completitud - Lab 06

**Entregable 1: Evidencia Gráfica**
- [ ] Captura de pantalla del comando `git log --oneline --graph --all` desde `dev_bob`
- [ ] Debe mostrar claramente la bifurcación y duplicación de commits

**Entregable 2: Documento Ejecutivo (PDF)**
Incluya los siguientes puntos:

1. **¿Por qué el `--force` fue necesario para Alice?**
   - Justifique técnicamente por qué Git rechazaría un push normal

2. **¿Por qué el `--force` está vetado en ambientes corporativos?**
   - Explique el daño causado a otros miembros del equipo

3. **El papel de los hashes criptográficos (SHA-1)**
   - Explique cómo los hashes cambian después del rebase
   - Por qué Bob experimenta divergencia temporal

4. **¿En qué momento exacto debió Alice realizar el squash?**
   - Defina la estrategia correcta (antes de empujar)
   - Distinga entre cambios **locales no publicados** vs **públicos compartidos**

---

## Entregables Finales

### De los Modelos de Colaboración (Lab 05)

Proporcione:

1. **Enlace al repositorio `proyecto-corporativo`**
   - Evidencia de Pull Request interno cerrado y fusionado
   - Commits visibles que muestren el flujo de trabajo

2. **Enlace al repositorio bifurcado `Spoon-Knife`**
   - Evidencia de que forkeó desde su perfil
   - Commit o PR enviado al repositorio original

3. **Conclusión Analítica (máximo 500 palabras)**
   - **Pregunta:** ¿Qué modelo utilizaría (Forking o Shared) si un compañero le pide ayuda para modificar su proyecto personal?
   - **Justifique:** De qué dependería esa decisión
   - **Analice:** Ventajas y desventajas de cada enfoque

### Del Análisis de Rebase (Lab 06)

Entregue:

1. **Evidencia Gráfica**
   - Captura clara de `git log --oneline --graph --all` desde dev_bob
   - Mostrar la bifurcación y duplicación explícitamente

2. **Documento Ejecutivo (Formato PDF)**
   - Portada con nombre, fecha y título
   - 4 secciones técnicas (ver sección anterior)
   - Conclusiones sobre mejores prácticas
   - Recomendaciones para equipos corporativos

---

## 🎓 Resumen de Competencias Adquiridas

✅ Autenticación criptográfica con SSH  
✅ Flujos de trabajo corporativos (Shared Repository)  
✅ Colaboración en equipos (Pull Requests, Code Review)  
✅ Resolución de merge conflicts  
✅ Flujos open source (Forking)  
✅ Sincronización con repositorios upstream  
✅ Rebase interactivo y reescritura de historial  
✅ Gestión de divergencias en repositorios compartidos  
✅ Auditoría visual del historial con git log  
✅ Mejores prácticas corporativas  

---

## 📞 Soporte y Referencias

- [GitHub SSH Documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [GitHub Pull Request Workflows](https://docs.github.com/en/pull-requests)
- [Pro Git - Rebasing](https://git-scm.com/book/en/v2/Git-Branching-Rebasing)
- [Atlassian Git Tutorials](https://www.atlassian.com/git/tutorials)

---

**Última actualización:** 26/05/2026  
**Estado:** Guía Completa - Listos para Laboratorios
