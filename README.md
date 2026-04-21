# 📧 gentle-email — Skill para Claude Code

Un skill para **Claude Code** que redacta correos electrónicos con tono gentil, educado, cálido y respetuoso. Funciona en **español latinoamericano** e **inglés** (detecta el idioma automáticamente).

---

## ✨ ¿Qué hace?

- Redacta correos completos con asunto, saludo, cuerpo y despedida
- Usa tono cálido y respetuoso, nunca agresivo ni frío
- Adapta el nivel de formalidad al contexto (formal, semiformal, amigable)
- Responde en español latinoamericano (tú/usted) o en inglés según el idioma del usuario
- Maneja situaciones difíciles con tacto: rechazos, quejas, disculpas, malas noticias

---

## 🚀 Instalación

### Opción 1 — Directa (recomendada)

1. Clona este repositorio o descarga los archivos:

```bash
git clone https://github.com/Erickro11/gentle-email.git
```

2. Copia la carpeta `gentle-email/` a tu directorio de skills de Claude Code:

**Windows:**
```bash
cp -r gentle-email "%USERPROFILE%\.claude\skills\gentle-email"
```

**macOS / Linux:**
```bash
cp -r gentle-email ~/.claude/skills/gentle-email
```

3. Reinicia Claude Code. ¡Listo! 🎉

---

### Opción 2 — Manual

1. Crea la carpeta `~/.claude/skills/gentle-email/`
2. Copia el archivo `SKILL.md` dentro de esa carpeta
3. Reinicia Claude Code

---

## 💬 Cómo usarlo

Una vez instalado, simplemente dile a Claude lo que necesitas. El skill se activa automáticamente:

```
"Escríbeme un correo para pedirle a mi cliente Roberto que pague su factura pendiente"
```

```
"Ayúdame a rechazar amablemente una oferta de trabajo de Laura Gómez"
```

```
"Necesito escribirle a mi proveedor para quejarme del servicio de internet"
```

```
"Write a polite follow-up email to my team about the deadline"
```

---

## 📋 Tipos de correo que maneja

| Tipo | Descripción |
|------|-------------|
| **Petición** | Solicitar algo con contexto y cortesía |
| **Recordatorio** | Hacer seguimiento sin presionar |
| **Disculpa** | Asumir responsabilidad con genuinidad |
| **Rechazo amable** | Declinar sin quemar puentes |
| **Queja** | Reportar problemas con firmeza y respeto |
| **Malas noticias** | Comunicar situaciones difíciles con tacto |

---

## 🛠️ Personalización

Puedes adaptar el skill editando el archivo `SKILL.md` con cualquier editor de texto (VS Code, Notepad, etc.).

### Cambiar el idioma por defecto

En la sección `## Idioma` al final del `SKILL.md`, puedes especificar que siempre redacte en un idioma específico:

```markdown
## Idioma
Redacta siempre en español, independientemente del idioma en que escriba el usuario.
```

### Agregar tu firma automática

En la sección `## Formato de salida`, añade tu firma:

```markdown
Cierra siempre con esta firma:
Saludos,
[Tu nombre]
[Tu cargo] | [Tu empresa]
[Tu email] | [Tu teléfono]
```

### Ajustar el tono

En `## Principios de tono gentil` puedes agregar reglas específicas para tu industria o contexto:

```markdown
- En correos a clientes, menciona siempre el número de cuenta o proyecto
- Evita emojis en comunicaciones formales
- Usa "estimado/a" en lugar de "hola" para correos corporativos
```

### Agregar tipos de correo personalizados

En `## Tipos comunes de correo` puedes agregar tu propio tipo:

```markdown
**Propuesta comercial**: Presenta la propuesta con beneficios claros,
incluye una llamada a la acción específica y ofrece una reunión de seguimiento.
```

---

## 📁 Estructura del repositorio

```
gentle-email/
├── SKILL.md      # Instrucciones del skill (el cerebro)
└── README.md     # Esta documentación
```

---

## 🤝 Contribuciones

¿Tienes ideas para mejorar el skill? ¡Abre un Pull Request o un Issue!

Algunas ideas de mejora:
- Soporte para plantillas de correo específicas por industria
- Ejemplos para más idiomas (portugués, francés)
- Variantes de tono ultra-formal para contextos legales o gubernamentales

---

## 📄 Licencia

MIT — úsalo, modifícalo y compártelo libremente.

---

*Creado con [Claude Code](https://claude.ai/code) + skill-creator* 🤖
