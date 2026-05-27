# Lab 01 - Autenticación SSH de Grado Corporativo

## 🎯 Objetivo
Establecer autenticación criptográfica profesional con GitHub usando SSH, eliminando completamente HTTPS.

## ⚠️ Requisito Crítico
**PROHIBIDO usar HTTPS.** Todo debe hacerse con SSH basado en EdDSA.

---

## 📋 Procedimiento Paso a Paso

### Paso 1: Generar el par de claves
```bash
ssh-keygen -t ed25519 -C "tu_correo@ejemplo.com"
```

### Paso 2: Aceptar configuración por defecto
- Presiona ENTER en las tres preguntas
- Ubicación: `~/.ssh/id_ed25519`
- Sin contraseña adicional

### Paso 3: Copiar la llave pública
```bash
cat ~/.ssh/id_ed25519.pub
```

Copia TODO el contenido (comienza con `ssh-ed25519` y termina con tu email).

### Paso 4: Agregar a GitHub
1. Ve a https://github.com/settings/keys
2. Click en "New SSH key"
3. Pega el contenido
4. Título: "Mi Laptop - Curso Git"
5. Guarda

### Paso 5: Verificar conexión
```bash
ssh -T git@github.com
```

Debes ver:
```
Hi USERNAME! You've successfully authenticated, but GitHub does not provide shell access.
```

---

## ✅ Checklist de Completitud

- [ ] Clave SSH generada
- [ ] Archivo `~/.ssh/id_ed25519.pub` contiene la clave pública
- [ ] Clave pública agregada a GitHub
- [ ] `ssh -T git@github.com` retorna mensaje de autenticación exitosa
- [ ] Puedes clonar repositorios con SSH sin contraseña

---

## 🔐 Notas de Seguridad

- **NUNCA** compartas `id_ed25519` (clave privada)
- **SIEMPRE** usa `id_ed25519.pub` (clave pública)
- EdDSA es más seguro y rápido que RSA
- Considera agregar frase de paso si el equipo es compartido

---

## 📚 Referencias
- [GitHub SSH Documentation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh)
- [SSH Key Passphrase](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/working-with-ssh-key-passphrases)
