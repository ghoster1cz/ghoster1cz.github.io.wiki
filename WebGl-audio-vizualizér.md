# Použití
Po prvním otevření (a scrollnutím) lze vidět všechny kategorie upravitelných parametrů
![První stránka](Images/full_first_screen.png)
Po kliknutí na kategorii se zobrazí všechny dostupné parametry kategorie
![Detail stránky](Images/full_first_screen_detailed.png)

# Render
Pro spuštění renderu klikněte na tlačítko vedle parametru "Song" v kategorii "Visualizer controls"
a  poté klikněte na tlačítko "apply settings"

Po kliknutí na tlačítko začne vykreslování
![Vykreslování hudby](Images/full_first_screen_song_play.png)

Po změně jakéhokoliv parametru je potřeba kliknout na tlačítko "apply settings"!

# Popis parametrů
## Render settings
![Render_settings](Images/Render_settings.png)
### Výběr modelu
Vykreslovaný model se řídí podle počtu bodů na kružnici
![Model code](Images/Models_parameters_code.png)
* Scaling_factor = (pozice od středu)^1.5
* Circle model -> lod = 80
* Square model -> lod = 4
* Triangle model -> lod = 3

### Number of models
Udává počet vykreslovaných modelů (Default: 100)

### Silence color
Udává barvu, kterou mají body ve spodní části válce.

(Default: RGBA(1, 0, 0, 0))

### Loud color
Udáva barvu, kterou mají body v horní části válce.

Dominance barvy záleží na hlasitosti daného frekvenčního rozsahu

(Default: RGBA(0, 1, 0, 1))

### Dodatek k barvám válce
Barva válce je přechod z Silent color na barvu udávanou pomocí hlasitosti frekvenčního rozsahu, který daný válec zabírá
![Vertex color_code](Images/Vertex_color_code.png)
![Position code](Images/Const_positions_code.png)
position.z je rovna z_transform

furthest_point = -1275

![Var position code](Images/Var_positions_code.png)

## Audio Parameters

![Audio_parameters](Images/Audio_parameters.png)
### Frequency range
Jaký celkový interval má analyzér snímat (udáváno v Hz)

(Default: 0 - 4kHz)
### Frequency interval
Velikost intervalu představující jedním modelem

Příklad (Frequency interval = 160 | Frequency blending = 0)
* první válec 0Hz - 160Hz
* druhý válec 160Hz - 320Hz
* ...

Pokud je zaškrtnutý checkbox "Use auto frequency interval" input Frequency interval je roven

("Frequency range maximum" - "Frequency range minimum" + "Frequency blending" * ("Number of models" - 1))/"Number of models"

(Default: 160Hz | "Use auto frequency interval" = true)
### Frequency blending
Jak moc se sledované frekvence modelu prolínají do sousedících modelů
Příklad (Frequency interval = 160 | Frequency blending = 5)
* první válec 0Hz - 165Hz
* druhý válec 155Hz = 325Hz

(Default: 5Hz)

### Sum method
Jak se mají hlasitosti v určitém intervalu sečíst

True sum udělá aritmetický průměr v daném intervalu
![True sum](Images/True_sum.png)

Altered sum udělá aritemtický průměr pouze nenulových frekvencí a poté jí dynamicky zvýší
![Altered sum](Images/Altered_sum.png)

## Camera settings
![Camera settings](Images/Camera_settings.png)
Slouží k určení pozice, cíle a natočení kamery