# Parlons · Aprende francés hablando

Web gratuita para aprender francés desde el español, sin registro. Todo funciona en el navegador y el progreso se guarda en tu equipo.

## Secciones

- **Hablar:** 86 situaciones de conversación guiada (20 por nivel más 6 generales) con cuatro tutores francófonos. Cada turno tiene traducción y tres respuestas sugeridas; puedes escribir o usar el micrófono.
- **Escuchar:** 800 diálogos (200 por nivel) con preguntas de comprensión, velocidad ajustable y transcripción.
- **Pronunciar:** 400 frases agrupadas por sonido (U francesa, R, vocales nasales, e muda, liaison…) con reconocimiento de voz.
- **Vocabulario:** 854 palabras en tarjetas con test de opción múltiple (4 alternativas). Cada tema se abre al acertar el 80 % del anterior.
- **Gramática:** 400 lecciones (100 por nivel) explicadas en español, con ejemplos, error típico y mini test.
- **Test de nivel** y **ruta del A1 al C2**.

Los niveles (básico, medio, difícil y avanzado) se desbloquean al ganar experiencia o al completar el anterior.

## Requisitos

La voz y el micrófono usan la Web Speech API del navegador. Funcionan mejor en Chrome o Edge con una voz francesa instalada.

## Estructura

```
index.html              # la web completa
data/dialogs-*.json     # diálogos por nivel
data/vocab-*.json       # vocabulario por nivel
data/pron-*.json        # frases de pronunciación por nivel
data/gram-*.json        # lecciones de gramática por nivel
data/conv-*.json        # situaciones de conversación por nivel
```

Para verla en local: `python3 -m http.server` en esta carpeta y abre http://localhost:8000.
