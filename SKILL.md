---
name: token-saver
description: Cambia entre modos de ahorro de tokens en OpenClaw. Usa cuando el usuario pida cambiar a modo ahorro, económico, turbo, ultra, o normal. También cuando pregunte cómo ahorrar tokens o reducir costos de API.
---

# Token Saver

Cambia la configuración de OpenClaw para optimizar el uso de tokens.

## Modos Disponibles

| Modo | Ahorro | Modelo | Thinking | Context |
|------|--------|--------|----------|---------|
| 🔥 **ultra** | 85% | Haiku | OFF | 80k |
| 💰 **ahorro** | 72% | Haiku → Sonnet | OFF | 100k |
| ⚖️ **normal** | 50% | Sonnet | LOW | 150k |
| 🚀 **turbo** | 0% | Opus | HIGH | 200k |

## Cómo Aplicar un Modo

1. Leer el perfil correspondiente de `profiles/{modo}.json`
2. Aplicar usando `gateway config.patch`
3. Confirmar al usuario

### Ejemplo: Aplicar modo ahorro

```
gateway config.patch con el contenido de profiles/ahorro.json
```

## Perfiles

### ultra (máximo ahorro - 85%)

Ideal para: tareas simples, consultas rápidas, scripts básicos.

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-3-5-haiku-latest"
      },
      "thinkingDefault": "off",
      "contextTokens": 80000
    }
  }
}
```

### ahorro (recomendado - 72%) ⭐

Ideal para: 90% del trabajo diario, desarrollo, documentación.

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-3-5-haiku-latest",
        "fallbacks": ["anthropic/claude-sonnet-4-5-20250514"]
      },
      "thinkingDefault": "off",
      "contextTokens": 100000
    }
  }
}
```

### normal (balance - 50%)

Ideal para: code reviews, refactoring, debugging moderado.

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-5-20250514"
      },
      "thinkingDefault": "low",
      "contextTokens": 150000
    }
  }
}
```

### turbo (máxima calidad - 0% ahorro)

Ideal para: problemas complejos, arquitectura, debugging difícil.

```json
{
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-opus-4-5-20250514"
      },
      "thinkingDefault": "high",
      "contextTokens": 200000
    }
  }
}
```

## Instrucciones para el Agente

Cuando el usuario pida cambiar de modo:

1. **Identificar el modo** solicitado (ahorro, normal, turbo, ultra)
2. **Leer el perfil** usando `read profiles/{modo}.json`
3. **Aplicar la configuración** usando:

```
gateway config.patch con:
{contenido del perfil JSON}
```

4. **Confirmar** al usuario qué modo se activó y sus características

## Triggers

Responde a frases como:
- "cambia a modo ahorro"
- "activa modo turbo"
- "quiero ahorrar tokens"
- "usa el modelo más barato"
- "necesito máxima calidad"
- "modo económico"
- "reduce costos"

## Notas

- El cambio requiere reinicio del gateway (automático con config.patch)
- El modo **ahorro** es el recomendado para uso diario
- Usa **turbo** solo cuando necesites máxima capacidad
- Los cambios persisten hasta que se cambien de nuevo
