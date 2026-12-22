# FRACTURA: PLUTÓN

Experiencia cinematográfica interactiva en 3D, sincronizada con tu MP3.
Usa personajes propios: un artillero con cañón de asedio contra máquinas cuadrúpedas.

## 1. Motor y justificación

**WebGL2 puro + GLSL propio**, sin librerías ni instalación.

- Corre en Chrome o Edge con la Radeon 660M.
- Control total del pipeline HDR (ACES, bloom selectivo, rayo volumétrico) sin pagar funciones que no se usan.
- UE5 y Unity HDRP son demasiado pesados para una iGPU.
- Godot 4 Forward+ trae niebla volumétrica y SSAO de fábrica, así que es la alternativa si luego quieres un editor visual.

Para cuidar la iGPU: resolución interna dinámica, tope de 1080p, una draw call por malla (instancing),
volumétricos a media resolución y 3 niveles de calidad (tecla Q).

## 2. Arquitectura

```
index.html ─ css/style.css
js/
 ├ math.js       vectores, matrices, ruido (CPU)
 ├ gl.js         programas, framebuffers, textura de ruido
 ├ geometry.js   mallas procedurales + clase Batch (instancing)
 ├ world.js      planeta (un solo mesh), 10 sectores en ruinas, fragmentos
 ├ actors.js     Gunner (animación procedural, IK) y Walkers (IA ligera)
 ├ fx.js         partículas, proyectiles, explosiones
 ├ audio.js      tu MP3 + sonido sintetizado (lluvia, truenos, zumbido, impactos)
 ├ renderer.js   pipeline de render
 ├ main.js       estados, timeline, controles, cámaras
 └ shaders/
    common.js    PBR Cook-Torrance, luz de área del rayo, niebla por altura
    surface.js   materiales (armadura, óxido, piel, roca) y sombras
    planet.js    superficie, grietas Voronoi, fragmentos
    sky.js       nubes, horizonte ámbar, espacio
    fx.js        lluvia reactiva, partículas, rayo volumétrico
    post.js      bloom, destello anamórfico, composición ACES
```

Render por cuadro:

```
sombras → escena HDR (actores, suelo, cielo, partículas, lluvia) → resolve MSAA
        → rayo volumétrico (1/2 res) → bloom (solo >1.0) → destello anamórfico
        → composición: aberración cromática, blur radial, ACES, viñeta, grano
```

Máquina de estados (manda `audio.currentTime`):

```
MENÚ ─Start→ 0:20 ASEDIO ─→ 0:37 SEGURO LIBRE ─(V)→ RAYO
                 └──────────────────┴──────────────────┘
        0:52 ASCENSO ORBITAL ─→ 1:02 EXPLOSIÓN ─→ 1:10 FINAL ─Reiniciar→ 0:20
```

## 3. Código fuente

Es todo lo que está en `js/`, comentado. Los shaders que pediste:

| Shader | Archivo | Nombres |
|---|---|---|
| Rayo volumétrico | shaders/fx.js | `volFS` (usa `fullVS` de sky.js) |
| Grietas Voronoi | shaders/planet.js | `planetVS`, `planetFS`, `cracks()` |
| Lluvia reactiva | shaders/fx.js | `rainVS`, `rainFS` |
| Nubes y horizonte | shaders/sky.js | `fullVS`, `skyFS` |

## 4. Cómo ejecutarlo en Windows

1. Descarga el ZIP, clic derecho → **Extraer todo**.
2. Abre la carpeta y haz doble clic en `index.html` (con Chrome o Edge).
3. **Cargar mi MP3** (debe durar al menos 1:10; no se sube a ningún lado).
4. **Start**: la canción salta a 0:20.
5. Haz clic en la pantalla para capturar el mouse (Esc lo suelta).

| Control | Acción |
|---|---|
| Mouse | apuntar |
| Clic derecho / Espacio | ráfagas |
| C / Tab | cambiar cámara |
| V o botón | quitar/poner el seguro del cañón (desde 0:37) |
| Clic izquierdo / rueda | potencia del rayo |
| P · M · Q · F | pausa · silenciar efectos · calidad · fps |

Si va lento: conecta el cargador, usa el modo de energía "Mejor rendimiento", cierra otras pestañas
y presiona Q hasta "baja". Revisa que la aceleración por hardware esté activada en el navegador.

## Límites conocidos

- Probado en Chrome con render por software y un MP3 de prueba. **Los FPS en tu Radeon 660M no están medidos.**
- Las nubes son capas de ruido con iluminación simulada, no volumétricas por raymarching.
- La oclusión ambiental es aproximada (contacto + ruido), no SSAO.
- Las normales salen de alturas procedurales; no hay mapas de imagen.
- Los modelos se generan por código: se ven bien en plano de película, pero de cerca parecen maniquíes.

## Atajos de prueba

`index.html?t=36` empieza en 0:36 · `&cam=fp` primera persona · `&v=1` sin seguro (con `t` mayor a 37).
