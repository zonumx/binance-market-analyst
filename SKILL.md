---
name: binance-market-analyst
description: Analista profesional de criptomonedas con alertas de precio e indicadores técnicos (RSI, MACD, Bollinger, EMA). Datos públicos de Binance, sin API key.
triggers:
  - analizar
  - soporte
  - resistencia
  - escáner
  - dashboard
  - tendencias
  - profundidad
  - oportunidades
  - precio
  - volumen
  - ganadores
  - perdedores
  - alerta
  - mis alertas
  - eliminar alerta
  - verificar alertas
  - btc
  - eth
  - mercado
---

# Binance Market Analyst (Avanzado)

Athena ahora puede:
- 📊 **Análisis técnico completo**: RSI, MACD, Bandas de Bollinger, medias móviles.
- 🔔 **Alertas de precio**: Configura alertas y te avisará cuando se activen.
- 📈 **Escáner de mercado**: Top ganadores, perdedores, mayor volumen.
- 📌 **Soportes y resistencias** dinámicos.

## Comandos

### Análisis avanzado
`analizar [símbolo]`
Ejemplo: `analizar BTCUSDT`
Devuelve: precio, cambio %, RSI, MACD, Bollinger, volumen relativo, libro de órdenes y niveles clave.

### Alertas de precio
- `alerta [símbolo] [precio] [arriba/abajo]`  
  Ejemplo: `alerta BTCUSDT 50000 arriba`
- `mis alertas` – lista todas las alertas activas.
- `eliminar alerta [id]` – elimina una alerta por su ID.
- `verificar alertas` – comprueba manualmente si alguna alerta se ha activado.

### Otros comandos
- `soporte [símbolo]` / `resistencia [símbolo]`
- `escáner` / `oportunidades`
- `dashboard`
- `profundidad [símbolo]`
- `precio [símbolo]`
- `volumen [símbolo]`
- `tendencias` / `ganadores` / `perdedores`

## Seguridad
- **Sin API keys**, solo endpoints públicos de Binance.
- Las alertas se guardan localmente en `~/.openclaw/workspace/alerts.json`.
- Código 100% abierto y auditable.