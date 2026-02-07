# 🦞💰 OpenClaw Token Saver

**Skill de OpenClaw para cambiar entre modos de ahorro de tokens.**

## 🚀 Instalación

```bash
clawhub install ElBrAyAn1967/openclaw-token-saver
```

O manualmente:
```bash
git clone https://github.com/ElBrAyAn1967/openclaw-token-saver.git ~/.openclaw/skills/token-saver
```

## 💬 Uso

Solo dile a tu agente:

- *"cambia a modo ahorro"*
- *"activa modo turbo"*
- *"quiero ahorrar tokens"*
- *"usa el modelo más económico"*

El agente detecta el skill automáticamente y aplica la configuración.

## 📊 Modos

| Modo | Ahorro | Modelo | Thinking | Ideal para |
|------|--------|--------|----------|------------|
| 🔥 **ultra** | 85% | Haiku | OFF | Tareas simples |
| 💰 **ahorro** | 72% | Haiku → Sonnet | OFF | Uso diario ⭐ |
| ⚖️ **normal** | 50% | Sonnet | LOW | Code reviews |
| 🚀 **turbo** | 0% | Opus | HIGH | Máxima calidad |

## 📁 Estructura

```
token-saver/
├── SKILL.md         # Instrucciones del skill
├── profiles/        # Configuraciones JSON
│   ├── ahorro.json
│   ├── normal.json
│   ├── turbo.json
│   └── ultra.json
└── README.md
```

## 📝 Licencia

MIT
