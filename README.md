[README.md](https://github.com/user-attachments/files/35837894/README.md)
# Kisetsu wo Dakishimete (PS1) — Traducción al español

Traducción no oficial al español de España de **Yarudora Series Vol. 2: Kisetsu wo Dakishimete** (季節を抱きしめて, PlayStation, 1998, Sugar & Rockets / Production I.G), versión japonesa de 2 discos (SCPS-10056 / SCPS-10057).

Versión del parche: **v1.0** · Fecha: 2026-12-03

![Antes y después](capturas/comparativa.png)

> **Versión 1.0.** Todo el guion está traducido e insertado y el juego se ha probado en emulador. Si encuentras algún error, abre una *issue* (hay una plantilla en `docs/`) y se corregirá en una versión posterior.

## Qué incluye
- **Guion completo** de los dos discos: las 23 escenas, todas las rutas, el horóscopo y las pistas de Tomoko.
- **Finales**: los 18 títulos de final malo y la lista de finales buenos y normales.
- **Menús y sistema**: título, opciones, controles, guardar/cargar/repetir, avisos de la tarjeta de memoria, aviso de cambio de disco, aviso de guardado de cada escena y menú de Extras con su galería.
- **Gráficos con texto redibujados** con tildes, eñes y signos ¿ ¡: botones del título, «DISCO 1/2», pantallas de datos, miniaturas de guardado, porcentaje de avance, «¡Enhorabuena!», controles y avisos.
- **Subtítulo en español** bajo el logotipo japonés: «Abrazando las estaciones».
- **Créditos finales**: cargos y encabezados en español; los nombres del equipo se conservan en japonés.
- Fuente del juego ampliada con tildes, eñes, signos de apertura y comillas latinas.

## Qué necesitas
- Tu propia copia del juego en **BIN/CUE** (una pista por disco, nombres de Redump). No se incluye.
- Comprueba que tu imagen coincide con esta versión:

| Disco | Archivo | SHA-1 | CRC32 |
|---|---|---|---|
| 1 | Yarudora Series Vol. 2 - Kisetsu o Dakishimete (Japan) (Disc 1).bin | `4a831d489c24afc9b68d17c5c1744aeeed932eab` | `EAA8D744` |
| 2 | Yarudora Series Vol. 2 - Kisetsu o Dakishimete (Japan) (Disc 2).bin | `73d0559ab5a7b62e8386b026030850db625ce164` | `7C6A0B35` |

- **Python 3** para el aplicador (o cualquier programa que aplique parches BPS).

## Instalación

### Windows
1. Descarga y descomprime el último archivo de [Releases](../../releases).
2. Haz doble clic en **`parche/Aplicar_en_Windows.bat`**.
3. Arrastra a la ventana el `.cue` (o el `.bin`) original de un disco y pulsa Intro.
4. Se crearán `Kisetsu wo Dakishimete (ES v1.0) (Disco N).bin` y su `.cue` junto a tu original. Repite con el otro disco.

### macOS
1. Descarga y descomprime el último archivo de [Releases](../../releases).
2. Haz doble clic en **`parche/Aplicar_en_Mac.command`**. Si macOS lo bloquea: clic derecho → *Abrir* → *Abrir*.
3. Arrastra a la ventana el `.cue` (o el `.bin`) original de un disco y pulsa Intro.
4. Se crearán `Kisetsu wo Dakishimete (ES v1.0) (Disco N).bin` y su `.cue`. Repite con el otro disco.
- Si no tienes Python 3, el script te indicará cómo instalarlo.

### Terminal (macOS, Linux o Windows)
```bash
python3 parche/aplicar_traduccion.py "/ruta/completa/a/Yarudora Series Vol. 2 - Kisetsu o Dakishimete (Japan) (Disc 1).cue"
```

El aplicador reconoce el disco y comprueba el original y el parche. Después verifica el resultado y genera un único `.bin` con su `.cue`. Nunca modifica tu original ni sobrescribe un resultado anterior.

### Parche BPS manual
Aplica `Kisetsu_ES_v1.0_Disco1.bps` / `Kisetsu_ES_v1.0_Disco2.bps` al `.bin` correspondiente con [ROM Patcher JS](https://www.marcrobledo.com/RomPatcher.js/), Flips o [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher). Después crea un `.cue` con:
```
FILE "nombre_del_bin_parcheado.bin" BINARY
  TRACK 01 MODE2/2352
    INDEX 01 00:00:00
```

| Resultado | SHA-1 | CRC32 |
|---|---|---|
| Disco 1 v1.0 | `aedaca6f440a1981ff6b50b108bec23415c3c80a` | `9D242E09` |
| Disco 2 v1.0 | `08240e269f2c2045c06d29b8c367d22f8ad9808f` | `50AADC4F` |

## Cómo jugar
- Probado en **RetroArch + PCSX ReARMed** con BIOS japonesa.
- Carga el `.cue` traducido. Para cambiar de disco cómodamente, crea un `.m3u` con los dos `.cue`:
  ```
  Kisetsu wo Dakishimete (ES v1.0) (Disco 1).cue
  Kisetsu wo Dakishimete (ES v1.0) (Disco 2).cue
  ```
- Activa la tarjeta de memoria: el disco 2 continúa la partida guardada al final del disco 1.

## Decisiones de traducción

| Elemento | Decisión | Motivo |
|---|---|---|
| Nombres de personajes | Romanización habitual sin macrones: Mayu, Tomoko, Shiromi… | Preferencia del proyecto |
| お姉さん | «la vecina guapa» | Es la vecina del protagonista |
| Logotipo «季節を抱きしめて» | Se mantiene, con el subtítulo «Abrazando las estaciones» debajo | Es un logotipo; el subtítulo ayuda a entender el título |
| Logotipo «やるドラ» | Se mantiene | Es el logotipo de la serie |
| Menús y sistema | Mismos términos que en las traducciones de *Sampaguita* y *Double Cast* | Coherencia con la serie Yarudora |
| Nombres del equipo en los créditos | Se mantienen en japonés | Solo se traducen cargos y encabezados |
| Rótulos de la ficha de partida (TIME, DATA, CLEAR SCENE, GOOD, NORMAL, BAD) | Se mantienen en inglés, como en el original; 達成率 → «AVANCE» | Fuente de píxeles con huecos fijos |
| Carteles, libros y decorado de las escenas | Se mantienen | Forman parte del dibujo |
| Mensajes internos de error del motor | Se mantienen en japonés | Solo para depuración; no salen en una partida normal |

Glosario completo: [`docs/glosario_v1.0.csv`](docs/glosario_v1.0.csv) · Decisiones: [`docs/decisiones_de_traduccion.md`](docs/decisiones_de_traduccion.md) · Voz de cada personaje: [`docs/criterios_de_estilo.md`](docs/criterios_de_estilo.md)

## Problemas conocidos
- Algunos gráficos de las escenas conservan texto en japonés: los mensajes de horóscopo y el mensaje firmado por Mayu que se ven en pantalla (escenas 3, 9, 13 y 17), los iconos del rincón de pistas de Tomoko, el libro «悲恋桜» y su página, y un aviso de error en la pantalla de un ordenador. Se traducirán en una versión posterior.
- La opción «1 2 3 4 y opciones» de la galería de Extras está traducida sin haberla visto en el juego. Si no corresponde, repórtalo.
- El cambio del disco 1 al 2, los créditos y las ramas finales solo se han comprobado fuera del juego, no jugando hasta ellos. Si ves algo raro, repórtalo.

## Cómo reportar un fallo
Abre una *issue* (plantilla en [`docs/plantilla_issue_reportar_fallo.md`](docs/plantilla_issue_reportar_fallo.md)) e incluye:
- Versión del parche y emulador o consola, con versión y núcleo.
- Dónde ocurre: disco, escena, pantalla, qué estabas haciendo.
- Qué esperabas y qué viste: texto cortado, sin traducir, errata, cuelgue…
- Captura y, si puedes, partida guardada o estado de RetroArch justo antes del fallo.
- Si es un cuelgue: ¿ocurre también con el juego original?

Las erratas y sugerencias de estilo también son bienvenidas.

## Uso de herramientas de IA
Este proyecto se ha realizado **con ayuda de herramientas de inteligencia artificial** (Claude, de Anthropic). La IA ha intervenido en el análisis técnico del disco, en la traducción de menús, sistema y parte del guion, y en el ajuste de longitud de los mensajes. También ha creado las herramientas de inserción y de redibujado de gráficos y las pruebas automáticas en emulador. Todo el trabajo se ha revisado y dirigido a mano, y se ha probado en emulador.

## Créditos
Traducción, herramientas y pruebas: FuchikomaRed

- Fuentes usadas en los gráficos: DejaVu Sans (licencia libre Bitstream Vera/DejaVu), Liberation Sans/Serif (OFL), Noto Sans/Serif CJK (OFL).
- Juego original © 1998 Sony Computer Entertainment / Sugar & Rockets / Production I.G.

## Aviso legal
Proyecto de aficionados sin ánimo de lucro, no afiliado a Sony Interactive Entertainment, Sugar & Rockets ni Production I.G. No se distribuye ningún contenido con derechos de autor: solo diferencias binarias. Necesitas tu propia copia legal del juego.
