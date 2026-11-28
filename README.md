# The Black Grimoire: Cursebreaker — Traducción al español (mod no oficial)

> **Aviso: esta traducción está hecha con Inteligencia Artificial, por lo que puede tener errores** (frases poco naturales, fallos de contexto, género o términos inconsistentes, textos en inglés). No ha sido revisada línea por línea por un traductor humano.

Proyecto de aficionados, sin relación con Olipa Games. *The Black Grimoire: Cursebreaker* y sus textos pertenecen a Olipa Games.

## Descarga

**[CursebreakerES-v1.2.zip](https://github.com/Cayupi/cursebreaker-es/releases/latest/download/CursebreakerES-v1.2.zip)** · Español neutro · Para la versión **1.5** del juego en Steam.

Traduce diálogos, respuestas, cinemáticas, misiones, objetos, rasgos, habilidades, logros, el mapa, menús e interacciones. Pueden quedar textos en inglés, sobre todo en imágenes.

**Novedades de la 1.2:** pone en español los nombres y las etiquetas del mapa, y unifica los nombres de lugares con los de diálogos y misiones.

**Novedades de la 1.1:** traduce las cinemáticas, que en la 1.0 salían en inglés, y mejora algunas frases.

## Instalar

1. Cierra el juego.
2. Descomprime el `.zip` en cualquier carpeta.
3. Haz doble clic en `Instalar.bat`.

Si ya tienes una versión anterior, instala la 1.2 encima: no hace falta desinstalar antes.

Si no encuentra el juego, abre PowerShell en esa carpeta:

```powershell
.\instalar.ps1 -Juego "D:\ruta\a\Cursebreaker"
```

Si aparece un error de permisos, ejecuta `Instalar.bat` como administrador.

## Desinstalar

Doble clic en `Desinstalar.bat`, o en Steam: *Propiedades → Archivos instalados → Verificar integridad*.

## Antes de instalar

- Modifica archivos del juego, incluido su código (`Assembly-CSharp.dll`), y añade `CursebreakerES.dll`. Úsalo bajo tu responsabilidad.
- Haz una copia de tus partidas.
- Si juegas en línea, desinstálalo antes.
- Tras una actualización del juego los textos vuelven al inglés. El instalador no modifica nada si la versión no coincide.
- El paquete no incluye archivos del juego: necesitas tu propia copia.

## Errores

Abre un *issue* indicando dónde aparece el texto; una captura ayuda mucho.

## Créditos

Usa [Mono.Cecil](https://github.com/jbevain/cecil), de Jb Evain (licencia MIT, incluida en el paquete).

---

*English: unofficial Spanish translation of The Black Grimoire: Cursebreaker. It was machine-translated with AI, so it may contain errors. No game files are included.*
