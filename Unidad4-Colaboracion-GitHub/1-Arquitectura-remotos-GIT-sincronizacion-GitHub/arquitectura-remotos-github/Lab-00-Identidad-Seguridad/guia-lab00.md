# 🔐 LAB 00: Identidad, Seguridad y Exploración

**Objetivo:** Preparar tu identidad profesional en GitHub y configurar autenticación segura  
**Duración:** 15-20 minutos  
**Requisitos:** Navegador web, correo electrónico válido

---

## 📋 Pasos a Realizar

### PASO 1: Crear Cuenta en GitHub

1. Abre https://github.com
2. Haz clic en **"Sign up"** (esquina superior derecha)
3. Completa los datos:
   - Email: Usa tu correo formal
   - Username: `juanperez-dev` (profesional, sin espacios)
   - Password: Contraseña fuerte (8+ caracteres, números, símbolos)
4. Haz clic en **"Create account"**
5. Selecciona plan **FREE** (es suficiente para aprender)
6. **Verifica tu email:** GitHub te enviará un código. Cópialo y pégalo

**Estado:** ✅ Cuenta GitHub creada y verificada

---

### PASO 2: Crear Tu Primer Repositorio

1. Una vez logeado, haz clic en **"+"** (arriba a la derecha) → **"New repository"**
2. Completa el formulario:
   - **Repository name:** `mi-primer-proyecto`
   - **Description:** "Mi primer proyecto en GitHub"
   - **Public:** Selecciona (para que sea visible)
3. **Checkboxes iniciales:**
   - ✅ Add a README file
   - ✅ Add .gitignore
   - Selecciona .gitignore template: "Python" (o tu lenguaje favorito)
4. Haz clic en **"Create repository"**

**Resultado esperado:**
- Página mostrando el repositorio `mi-primer-proyecto`
- Archivo `README.md` visible
- Archivo `.gitignore` creado

**Estado:** ✅ Repositorio creado con README y .gitignore

---

### PASO 3: Editar README.md con Markdown

En la página del repositorio, verás el archivo `README.md` renderizado.

1. Haz clic en el **lápiz** (Edit) al lado de "README.md"
2. Reemplaza el contenido con:

```markdown
# Mi Primer Proyecto 🚀

## Bienvenida

Mi nombre es **Juan Pérez** y este es mi primer proyecto en GitHub.

## Sobre mí

- 👨‍💻 Desarrollador Full Stack
- 📚 Estudiante de Git y Control de Versiones
- 🎯 Objetivo: Dominar flujos de trabajo profesionales

## Tecnologías

- HTML5
- CSS3
- JavaScript

## Cómo usar este proyecto

1. Clone el repositorio
2. Abra `index.html` en su navegador
3. ¡Disfrute!

## Contacto

- Email: juanperez@ejemplo.com
- GitHub: @juanperez-dev

---

**Última actualización:** 26/05/2026
```

3. En la parte inferior, haz clic en **"Commit changes"**
4. Deja el mensaje predeterminado: "Update README.md"
5. Confirma el commit

**Estado:** ✅ README.md editado con Markdown profesional

---

### PASO 4: Generar Token PAT (Personal Access Token)

El Token PAT es una contraseña segura que usarás en la terminal en lugar de tu contraseña real.

1. Haz clic en tu **foto de perfil** (esquina superior derecha)
2. Selecciona **"Settings"**
3. En el menú izquierdo, baja hasta **"Developer settings"**
4. Selecciona **"Personal access tokens (classic)"**
5. Haz clic en **"Generate new token (classic)"**
6. Completa:
   - **Note:** "Git en Terminal"
   - **Expiration:** "30 days" (o la duración que prefieras)
7. **Selecciona SOLO el permiso:**
   - ✅ `repo` (para acceso a repositorios)
   - Deja todo lo demás sin seleccionar
8. Haz clic en **"Generate token"** (abajo)
9. **COPIA INMEDIATAMENTE el token** que aparece (es la única vez que lo verás)

**⚠️ IMPORTANTE:**
- Guarda este token en un lugar seguro (archivo de texto encriptado)
- NO lo compartas con nadie
- NO lo publiques en GitHub
- Este token actúa como contraseña

**Token de ejemplo (NO uses este):**
```
ghp_1a2b3c4d5e6f7g8h9i0j1k2l3m4n5o6p7q
```

**Estado:** ✅ Token PAT generado y guardado de forma segura

---

## 📸 Entregable

**Archivo a capturar:** `GitHubIntro_TuNombre_TuApellido.png`

Toma una captura de pantalla mostrando:
- Tu perfil de GitHub
- El repositorio `mi-primer-proyecto`
- El archivo README.md renderizado con tu información personal

**Ejemplo de lo que debe verse:**
```
GitHubIntro_JuanPerez_Perez.png
└─ Pantalla con:
   ├─ Nombre de usuario: @juanperez-dev
   ├─ Repositorio: mi-primer-proyecto
   └─ README.md con tu biografía profesional
```

---

## 🔑 Información Para Próximos Labs

Guarda esta información para usarla en Lab 01:

```
USERNAME:        [Tu username GitHub]
REPOSITORIO:     mi-primer-proyecto
URL HTTPS:       https://github.com/[username]/mi-primer-proyecto.git
TOKEN PAT:       ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxx
EMAIL:           [Tu correo registrado]
```

---

## ✅ Validación Final

- [ ] Cuenta GitHub creada y verificada
- [ ] Repositorio `mi-primer-proyecto` existe
- [ ] README.md editado y guardado
- [ ] Token PAT generado y guardado
- [ ] Screenshot capturado

---

## 💡 Tips Importantes

1. **Markdown es importante:** Los archivos README.md son tu carta de presentación
2. **Token > Contraseña:** Por seguridad, GitHub no permite contraseña real en terminal
3. **Public Repositories:** Para aprender, es bueno tener repos públicos
4. **Verificar Email:** GitHub funciona mejor con email verificado

---

**Lab 00 completado.** ✅

Continúa con [Lab 01: Arquitectura Remota y Sincronización](../Lab-01-Arquitectura-Remota/guia-lab01.md)
