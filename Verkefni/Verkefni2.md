# Tímaverkefni 2

- Námsmat 15% af heildareinkunn
- Einstaklingsverkefni
- Viðfangsefni: asyncio, DFPlayer

---

### 1. Samtímakóðavirkni (**30%**)

Eins og þú veist þá höfum við í ákveðnum tilfellum ekki getað notað *sleep* í forritunum okkar af því að það stoppar (e. blocks) keyrslu forritsins. Við höfum því þurft að nota annaðhvort *ticks_ms* eða *Timer* í stað þess. Það eru til fleiri leiðir  og ein af þeim er að finna í safninu `asyncio` sem er innbyggt í Micropython.

`asyncio` (Asynchronous I/O) safnið inniheldur klasa og föll sem eru notuð þegar forrit þarf að bíða lengi eftir að einhver aðgerð klárist, t.d. sækja eða senda gögn á neti, aðgerðir sem taka langan tíma en krefjast ekki mikils vinnuframlags frá örgjörva. Annað í forritinu getur þá haldið áfram að keyra á meðan beðið er eftir t.d. netsamskiptum. Sjá nánar [asyncio safnið (micropython)](https://docs.micropython.org/en/latest/library/asyncio.html#) og [guide to MicroPython's asyncio](https://github.com/peterhinch/micropython-async/blob/master/v3/docs/TUTORIAL.md)

<details>
<summary>Kóðadæmi: Stöðugt blikkandi LED og svo NeoPixel sem blikkar ef takka er haldið niðri: </summary>
<br>
  
```python
# Kóðadæmið (tengingar og keysla) í wokwi: https://wokwi.com/projects/472970823460144129

from machine import Pin
from neopixel import NeoPixel
import asyncio

led = Pin(2, Pin.OUT)
neo = NeoPixel(Pin(48), 1)
takki_neo = Pin(4, Pin.IN, Pin.PULL_UP)
neo_blikkar = False

# Fall sem hefur orðið async á undan skilgreiningu kallast coroutine
async def blikka_led(led_ljos, blikktimi):
    # Þessi while lykkja verður alveg sjálfstæð, sleep í henni 
    # hefur ekki áhrif annars staðar í forritinu
    while True:
        led_ljos.value(1)
        # bíðum eftir að sleep hefur klárast áður en við slökkvum á led_ljos
        await asyncio.sleep_ms(blikktimi)
        led_ljos.value(0)
        await asyncio.sleep_ms(blikktimi)
        
async def blikka_neo():
    while True:
        if neo_blikkar == True:
            neo[0] = [3, 0, 0]
            neo.write()
            await asyncio.sleep_ms(500)
            neo[0] = [0, 3, 0]
            neo.write()
            await asyncio.sleep_ms(500)
        else:
            neo[0] = [0, 0, 0]
            neo.write()
        # Þetta sleep er notað til að halda while lykkjunni gangandi
        await asyncio.sleep_ms(50)

# Þetta verður main fallið í forritinu og það verður að vera async
async def main():
    global neo_blikkar # til að geta breytt gildið í global breytunni neo_blikkar
    
    # Hér skráum við og ræsum þau föll sem eiga að keyra async
    asyncio.create_task(blikka_led(led, 250))
    asyncio.create_task(blikka_neo())

    # Þetta verður aðal while lykkja forritins, hér má gera hluti sem 
    # ekki krefjast async, eins og t.d. að lesa frá tökkum. Hér má
    # ekki nota hefðbundið sleep
    while True:
        if takki_neo.value() == 0:
            neo_blikkar = True
        else:
            neo_blikkar = False   

        # Þetta sleep er notað til að halda while lykkjunni gangandi
        await asyncio.sleep_ms(25)         

# Köllum á main fallið með þessari aðferð
asyncio.run(main())
```

</details>

> [!Note]
> Það verður að hafa while True lykkju í main með tíma td. `await asyncio.sleep_ms(0)` þó hún geri ekki neitt, þetta er til að main hætti ekki strax, það er líka hægt að hafa fastan tíma á main fallinu. Mundu alltaf að hafa await asyncio.sleep_ms() inni í lykkju svo hún læsi ekki örgjörvanum.



<!--
Lestu allt um `asyncio` [hér](https://www.donskytech.com/discovering-esp-now-in-micropython-with-asyncio/#htoc-basics-of-asynchronous-programming
) (lestu að kaflanum *How to install Asynchronous ESP-NOW(aioespnow) in Micropython*) og skoðaðu sérstaklega vel kóðadæmin sem sýna muninn á samstilltum (e. synchronous) og ósamstilltum (e. asynchronous) kóða.
-->

#### Verkefnið
1. Láttu MG996R servo snúa hausnum til beggja hliðar og á sama tíma eiga augun að blikka, notaðu `asyncio`.

---

### 2. DFPlayer (**30%**) 

Festu hátalara með að líma segul við [MG996 servo festingu](https://github.com/VESM3/IOT/blob/main/Myndir/samsettning/mount_servo.jpg) við háls og tengdu svo víra við brauðbretti. Bættu DFPlayer spilarann við á breadboard-ið eftir þessari mynd:

![tengingar](https://raw.githubusercontent.com/VESM3/IOT/refs/heads/main/Myndir/dfplayer_tengingar.png)


Það er til micropython asyncio [rekill](https://github.com/Muhlex/dfplayer-mp) (e. driver) með sýnidæmum fyrir [DFPlayer MP3](https://wiki.dfrobot.com/DFPlayer_Mini_SKU_DFR0299) spilarann sem þú þarft að nota. 

Til að setja rekilinn inn þarftu að afrita [þessar](https://github.com/Muhlex/dfplayer-mp/tree/main/src/dfplayer) skrár og setja í möppu sem á að heita *dfplayer* í *lib* möppunni á rótinni á ESP-num:

```bash
lib/
└── dfplayer/
    ├── __init__.py
    └── dfplayer.py
```

Á SD kortinu *verða* svo allar hljóðskrár að vera í möppum. Möppurnar verða að heita 01, 02, 03 o.s.frv. Skrárnar í möppunum *verða* að heita 001.mp3, 002.mp3 o.s.frv. Ef nafn á að vera á skránni þarf það að koma á eftir tölunum, t.d. 001_abc.mp3.

<details>
<summary>Kóðasýnidæmi</summary>
<br>
  
```python
from machine import Pin, ADC
import asyncio
from lib.dfplayer import DFPlayer

df = DFPlayer(2)  # using UART 
df.init(tx=17, rx=16)  # tx á esp tengist í rx á mp3

async def main():
    
    await df.wait_available()  # optional; making sure DFPlayer finished booting
    await df.volume(15)
    await df.play(1, 1)  # folder 1, file 1
    await asyncio.sleep_ms(0)  # þarf ekki í þessu tilfelli en má vera

asyncio.run(main())
```

</details>


#### Verkefnið:

1. Notaðu eftirfarandi [halloween lagabút](https://github.com/VESM3/IOT/blob/main/Efni/001.mp3) frá freesound.org.  
2. Notaðu takka til að hefja og stöðva lagabútinn. Skoðaðu [DFPlayer class](https://github.com/Muhlex/dfplayer-mp/blob/main/src/dfplayer/dfplayer.py) og [takkar](https://github.com/VESM2VT/ESP32/blob/main/kennsluefni/digital.md#takkar---pull-up-og-pull-down)

---

### 3. Talking skull.  (**40%**)  

Lestu greinina [Create the Ultimate Talking Skull with the Wee Little Talker](https://www.nutsvolts.com/magazine/article/create-the-ultimate-talking-skull-with-the-wee-little-talker) eftir Steve Koci.

#### Verkefnið:

Búðu til eftirfarandi [Talking skull senu](https://github.com/VESM3/IOT/blob/main/Myndir/TalkingSkull.MP4):

1. Byrjun: Fígúran er í upphafsstöðu; horfir fram, leds eru slökkt, er með lokaðan munn.
2. Þegar ýtt er á takkann þá spilast hljóðskráin með [hlátur](https://github.com/VESM3/IOT/blob/main/Efni/002.mp3).
3. Þegar hláturinn byrjar í hljóðskrá þá; blikka augun, MG996R servo snýr haus til beggja hliðar og kjálkinn hreyfist í takt við hláturinn, þetta gerist samtímis (async). Notaðu DAC pinnann á DFPlayer-num, tengdan inn á ACD pinna 14 á ESP til nota hljóðið/hljóðbylgjurnar til að stjórna kjálkanum.
4. Endir: Þegar hljóðskrá [klárast](https://github.com/Muhlex/dfplayer-mp#await-playback-end) þá á MG996R servo að fara aftur í upphafstöðu (þ.e horfa fram), slökkva leds í augum og vera með lokaðan munn.

![Flæðirit fyrir senuna](https://github.com/VESM3/IOT/blob/main/Myndir/sena.svg)

![Tengimynd](https://raw.githubusercontent.com/VESM3/IOT/refs/heads/main/Myndir/hauskupa_allar_tengingar_h25.png)

**Bjargir:** 
+ [Hliðræn gildi](https://github.com/VESM1VS/AFANGI/blob/main/Kennsluefni/analog.md)
+ map_range fallið:
  ```python
  def map_range(tala, in_min, in_max, out_min, out_max):
    return (tala - in_min) * (out_max - out_min) // (in_max - in_min) + out_min
  ```
+ klemmufall:
  ```python
  def klemma(gildi, min_gildi, max_gildi):
    return max(min_gildi, min(gildi, max_gildi)
  ```

<!--
#### Ítarefni
- [MSGEQ7 (datasheet)](https://www.sparkfun.com/datasheets/Components/General/MSGEQ7.pdf) íhlutur til að gera kjálkasamhæfingu enn betri. [Handling Noise When Working with the MSGEQ7](https://www.eeweb.com/handling-noise-when-working-with-the-msgeq7-audio-spectrum-analyzer/)_
- Notaðu [KA2284](https://protosupplies.com/product/ka2284-voltage-level-indicator-module/) með micro servo, [tengimynd](https://raw.githubusercontent.com/VESM3/IOT/refs/heads/main/Myndir/ka2284_dfplayer.png). 
- [JawDuino](http://buttonbanger.com/?page_id=137) ([pdf](https://github.com/VESM3/IOT/blob/main/Efni/jawduino.pdf)) 
-->

---

## Námsmat og skil

- Skilaðu öllum kóða í Canvas. Passaðu að þú getir útskýrt kóðann sem þú skilar fyrir kennara.
- Yfirferð á sér stað í tíma. Einkunn fyrir hvern lið: 
    - 10 lausn er vel útfærð.
    - 7.5 lausn er smávægilega ábótavant (vantar smá upp á).
    - 5 lausn er ábótavant, helmingur er vel útfærður.
    - 2.5 lausn er stórlega ábótavant, en tíma- og kóðavinna lögð í lausn.
    - 0 lausn vantar eða óunnin.
