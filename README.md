# hod-spanish
Parche de traducción al español de Castlevania: Harmony of Dissonance

El parche solo modifica los textos, no cambia gráficos. Los caracteres que se muestran en imágenes se mantienen en su versión original afectando en su mayoría a los menús.

[Vídeo demostración.](https://youtu.be/tRBpHLWBUSM)

## ¿Cómo aplicar el parche?
- Disponer de una (ROM) USA de Castlevania: Harmony of Dissonance. (DSVania solo funciona la ROM USA por eso el parche solo es compatible con esta región).
- [Descargar el parche hod-spanish.ips](./hod-spanish.ips).
- [Aplicar el parche](https://www.romhacking.net/patch/) a la ROM.

```
Database match: Castlevania - Harmony of Dissonance (USA)
Database: No-Intro: Game Boy Advance (v. 20210227-023848)
File/ROM SHA-1: B90DA0D9BE0B3A0893CD9E2C399056BCF9579E21
File/ROM CRC32: 88C1B562
```

### Compatibilidad
Para agregar tildes y caracteres del español ha sido necesario alterar la fuente gráfica del juego y eso choca con los parches visuales.

### hod-spanish + Recolor by JonataGuitar and sorrow
1. Aplicar el parche [Recolor by JonataGuitar and sorrow](https://www.romhacking.net/hacks/7086)
2. Aplicar el [parche hod-spanish-compatibility-recolor1.0.ips](./hod-spanish-compatibility-recolor1.0.ips) al resultado anterior

Si se desea combinar con **REharmonized** el orden de aplicación de parches sería:
1. [REharmonized](https://www.romhacking.net/hacks/9975)
2. [Recolor by JonataGuitar and sorrow](https://www.romhacking.net/hacks/7086)
3. [hod-spanish-compatibility-recolor1.0.ips](./hod-spanish-compatibility-recolor1.0.ip)

### hod-spanish + Visual Improvement (Pemburu Vampir)
1. Aplicar el parche [Visual Improvement](https://www.romhacking.net/hacks/9086)
2. Aplicar el [parche hod-spanish-compatibility-visual-improvement1.2.9.ips](./hod-spanish-compatibility-visual-improvement1.2.9.ips) al resultado anterior

Si se desea combinar con **REharmonized** el orden de aplicación de parches sería:
1. [REharmonized](https://www.romhacking.net/hacks/9975)
2. [Visual Improvement](https://www.romhacking.net/hacks/9086)
3. [hod-spanish-compatibility-visual-improvement1.2.9.ips](./hod-spanish-compatibility-visual-improvement1.2.9.ips)

### hod-spanish + REharmonized sin arreglo visual
1. [REharmonized](https://www.romhacking.net/hacks/9975)
2. [hod-spanish.ips](./hod-spanish-compatibility-visual-improvement1.2.9.ips)

### hod-spanish + REharmonized + arreglo visual + parches de suerte luckyJuste
En el juego original la suerte no tiene efecto en la tasa de caída de objetos ni críticos. luckyJuste lo soluciona haciendo que los objetos que suman suerte tengan relevancia.
1. [REharmonized](https://www.romhacking.net/hacks/9975)
2. [luckyJuste-drop](https://www.romhacking.net/hacks/10165)
3. [luckyJuste-critical](https://www.romhacking.net/hacks/10165)
4. Parche visual (elegir entre *Recolor* o *Visual Improvement*)
5. Parche de traducción y compatibilidad (según el parche visual *hod-spanish-compatibility-[recolor/visual-improvement]*)


## Decisiones creativas
- Se ha intentado mantener una traducción cercana al original basada en las referencias obtenidas
- Se mantienen los nombres originales de las canciones
- Las descripciones de algunas pistas y llaves se han adaptado para facilitar la exploración al jugador:
  - Llave Cráneo: Abre las puertas verdes con diseño de calavera verdes. (Originalmente no se indica el color verde)
  - Llave Portal
    - Lure Key: en versión original. Lure viene a significar "señuelo" o "atraer", esa atracción evoca como el portal te traspasa de un castillo a otro. En español "Llave Señuelo" no encaja demasiado.
    - Abre las puertas con brillo arcoiris. (Originalmente se indica un brillo dorado).
  - JB's Bracelet: traducido como Brazalete JB.
  - MK's Bracelet: traducido como Brazalete MK. En la conversación donde se obtiene el brazalete, Maxim indica que el objeto permite abrir una puerta, en la descripción se detalla que es la puerta con brillo ámbar.
  - Llave compuerta: Úsala en la cabeza de león en la caverna. (Más específica que la pista original.)
  - Pista 1: Drena las cuevas en la cabeza de león con la llave. (Es más específico que la pista original que habla simplemente de un posible mecanismo de drenaje.)
  - Pista 2: Los ojos de la diosa señalan un pasadizo secreto en el acueducto. (Se agrega la pisa de la zona del acueducto.)
  - Pista 3: Agáchate (pulsa ABAJO) en un portal para ir a un lugar diferente.
  - Bullet Tip: traducido como "Alma Christopher".
  - Cipher's Charm: traducido como "Cristal de Sypha".
  - Crushing Stone: Traducido como "Punta Demoledora". Es la modificación del látigo que rompe muros.
  - Red Stone: Las modificaciones del látigo con esta estructura se traducen como "Gema Roja".
  - Crush Boots: Botas de Choque. Son las botas que rompen techos.

## Limitaciones técnicas

- Cada campo tiene un límite de longitud teórico según el lo que se puede intepretar del juego original:
  - 16 caracteres: nombres de objeto, personajes y enemigos. Hay algunos nombres que con 16 letras no se ven bien porque ocupan demasiado y se salen de su caja por lo que hay que recortar.
  - ~37-40 caracteres: en diálogos, descripciones
  - 23 caracteres: en títulos de pista
- La fuente del juego parcheada agrega tildes (á,é,í,ó,ú,ñ,ü,Á,É,Í,Ó,Ú,Ñ), eñe  y los signos `¿`/`¡` para diálogos y descripciones de objetos.
- En nombres de objetos y enemigos los caracteres ÁÉÍÚÑü¿¡ no están soportados porque no se ha encontrado ningún elemento con esas letras. Estos términos se muestran en el juego con otra fuente.

## Estructura e información del proyecto

- `references/hod-texts-original/`: textos originales en inglés (extraídos de la ROM USA con el editor [DSVania](https://www.romhacking.net/community/4318)), en formato CSV (`0xHEX,"texto"`). Es la fuente de la traducción, no se modifica.
- `hod-texts-spanish/`: textos traducidos al español para importar a la ROM con DSVania. Misma estructura que los originales.
- `references/` (resto de archivos): material de apoyo consultado durante la traducción (terminología, nombres correctos según el japonés original, guías de objetos/enemigos, walkthrough en español, parche de corrección de textos en inglés). No se traducen ni se modifican.
- `SKILL.md`: definición del flujo de trabajo y las reglas de traducción seguidas.
- `dev`: información para desarrolladores.
    -  Explicación del proceso de desarrollo
    - "Hackeo" de DSVania para incorporar tildes
    - Incluye el .ips para agregar tildes a la ROM original
    - Script `rom-patcher.ps1`para generar ayudar en la generación del parche con múltiples combinaciones
    - Para generar el parche de compatibilidad con Visual Improvement:
      - Sustituir el archivo `dsvlib/text.rb`de DSVania por el de este proyecto
      - Generar una `ROM USA + Visual Improvement + spanish chars`
      - Inyectar los textos traducidos con DSVania a la ROM del paso anterior
      - Generar el parche con `ROM USA + Visual Improvement` y la `ROM USA + Visual Improvement + spanish chars` traducida
    - Para generar el parche de compatibilidad con Recolor JonataGuitar and Sorrow:
      - Sustituir el archivo `text.rb`de DSVania por el de este proyecto
      - Generar una `ROM USA + Recolor JonataGuitar + spanish chars`
      - Inyectar los textos traducidos con DSVania a la ROM del paso anterior
      - Generar el parche con `ROM USA + Recolor JonataGuitar` y la `ROM USA + Recolor JonataGuitar + spanish chars` traducida

## Credits
- AlexArroyoDuque
- [Marc Robledo — RomPatcher.js](https://github.com/marcrobledo/RomPatcher.js)
- [Romhacking.net](https://www.romhacking.net)
- [-SuXei999-](https://www.youtube.com/@-suxei999-4) por su paciencia, generosidad y atención a los detalles, ha sido de gran ayuda para elevar la calidad del parche.
- [spiffy, Location fix](http://www.romhacking.net/community/3923/)
- leomontenegro6 y las personas que participaron en [chod-traducao-ptbr](https://github.com/leomontenegro6/chod-traducao-ptbr), cuyo trabajo previo sobre la traducción brasileña, las fuentes y la codificación fue una referencia fundamental.
- [LagoLunatic, DSVania Edit creator](https://www.romhacking.net/community/4318)
- [Efrem Orizzonte, item list](https://gamefaqs.gamespot.com/gba/554981-castlevania-harmony-of-dissonance/faqs/19328)
- [Uriel Laurito, spanish translation](https://gamefaqs.gamespot.com/gba/554981-castlevania-harmony-of-dissonance/faqs/24513)
- [BFrayne, translation guide](https://gamefaqs.gamespot.com/gba/554981-castlevania-harmony-of-dissonance/faqs/17572)
- [Efrem Orizzonte, monster list](https://gamefaqs.gamespot.com/gba/554981-castlevania-harmony-of-dissonance/faqs/19329)
- [spiffy, location fixes patch](http://www.romhacking.net/community/3923)
