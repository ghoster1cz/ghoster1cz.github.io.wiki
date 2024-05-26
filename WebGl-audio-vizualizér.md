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

Barva je udávána desetinými hodnotamy mezi 0 až 1

(Default: RGBA(1, 0, 0, 0))

### Loud color
Udáva barvu, kterou mají body v horní části válce.

Dominance barvy záleží na hlasitosti daného frekvenčního rozsahu

Barva je udávána desetinými hodnotamy mezi 0 až 1

(Default: RGBA(0, 1, 0, 1))

### Dodatek k barvám válce
Barva je udávaná pomocí hlasitosti frekvenčního rozsahu, který daný válec zabírá
![Vertex color_code](Images/Vertex_color_code.png)
![Position code](Images/Const_positions_code.png)