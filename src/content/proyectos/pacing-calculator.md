---
title: "TT Pacing Optimizer: calculadora de ritmo para contrarreloj de ciclismo"
description: "App en Python y Streamlit que, a partir del GPX de una etapa y del perfil fisiológico del ciclista, calcula la distribución óptima de potencia tramo a tramo teniendo en cuenta el viento, la rodadura y las subidas para minimizar el tiempo sin agotar la reserva anaeróbica."
date: 2026-12-17
tags: ["Python", "Streamlit", "GPX", "Ciclismo", "Física aplicada"]
repoUrl: "https://github.com/AitorArcas/PacingCalculator"
---

## El problema

En una contrarreloj de ciclismo, repartir los vatios de forma constante no es
lo más rápido. Con subidas, bajadas y viento, cada tramo del recorrido exige
un esfuerzo distinto, y gastar demasiado pronto la reserva anaeróbica (W')
puede costar la carrera al final. Quería una herramienta que, con el GPX real
de la etapa y mi propio perfil fisiológico, me dijera dónde apretar, dónde
recuperar y cuánto margen dejar para el final.

## Cómo funciona

<iframe src="/media/pacing-calculator/TTPacingAnimacion.html" title="Animación de TT Pacing Optimizer" loading="lazy" sandbox="allow-scripts" style="width:100%;  aspect-ratio:4/3;border:0;border-radius:8px"></iframe>

Subes el GPX de la etapa, introduces tu FTP, tu W', tu CdA y el resto de datos
del perfil, eliges la fuente de viento y la app devuelve un plan completo de
potencia y velocidad tramo a tramo:

- **Lectura del GPX:** parsea pistas y rutas, suaviza la altitud y remuestrea
  el recorrido en tramos regulares (250 m por defecto), calculando también el
  rumbo de cada tramo.
- **Modelo físico** (Martin et al., 2002): tiene en cuenta la resistencia
  aerodinámica, la rodadura del neumático contra el asfalto, la gravedad en
  subidas y bajadas y las pérdidas de transmisión. La densidad del aire se
  calcula según la altitud y la temperatura de la ruta.
- **Viento real o manual:** usa la previsión horaria gratuita de Open-Meteo
  (sin API key) proyectada sobre el rumbo de cada tramo, o un viento fijo
  introducido a mano.
- **Optimización por programación dinámica:** elige el nivel de potencia de
  cada tramo para minimizar el tiempo total con una restricción dura de
  `W' ≥ 0` en todo el recorrido, gastando la reserva por encima del FTP y
  recuperándola de forma exponencial por debajo.
- **App Streamlit en español:** incluye la barra lateral con el perfil del
  ciclista, métricas del plan, gráficos interactivos de altitud, potencia,
  tiempo acumulado y W' restante, un mapa del recorrido coloreado por esfuerzo
  y ayuda contextual en cada campo.
- **Exportación:** descarga el plan completo en CSV y una captura PNG con los
  números clave y los gráficos, lista para llevar al móvil.

## Decisiones técnicas

- **Núcleo separado de la interfaz:** el paquete `pacing/` (física, GPX,
  optimizador y viento) no depende de Streamlit ni hace red en los tests; la
  app solo orquesta.
- **Optimización con restricción explícita de W':** en lugar de heurísticas,
  el reparto de potencia sale de una programación dinámica sobre el estado de
  la reserva anaeróbica.
- **Tests y CI:** suite en pytest sobre física, optimizador, viento, interfaz
  y generación del informe PNG, ejecutada en GitHub Actions en cada push.
- **Despliegue sencillo:** pensado para Streamlit Community Cloud, sin
  secretos ni API keys gracias a Open-Meteo.

## Qué aprendí

A modelar un problema real de deporte desde cero con física y optimización:
traducir a código cómo interactúan viento, pendiente y rodadura sobre una
bicicleta y usar programación dinámica para resolver el reparto de esfuerzo
como un problema de decisión tramo a tramo. También a estructurar un proyecto
con un núcleo reutilizable, tests automatizados e integración continua.

## Sobre el código

El proyecto está publicado en [GitHub](https://github.com/AitorArcas/PacingCalculator)
bajo licencia MIT.
