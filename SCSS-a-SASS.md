# Instalace

Instalace pomocí extension do VS - "Live Sass Compiler" v6.0.2 (Možná už větší). Následně úplně dole v pravém rohu dejte tlačítko "Watch Sass" (U mě jako první)
![image](https://user-images.githubusercontent.com/83949689/218591414-a18ae153-cc75-4e94-a634-28070bdfa6c6.png)

Jakmile vytvoříte jakýkoliv soubor s koncovkou .scss, tak bude automaticky zkompilován do souboru .css a .map (Ten plně ignorujte)
# SCSS
Linkujte vždy na CSS v HTML souborech a twigu, SCSS je jenom nezkompilovaná verze.

`@use 'variables';` - Najde soubor, který začíná komentářem `//variables.scss` a importuje ho. <br>

`variables.$primary-color`; - Ze souboru variables využije proměnnou primary color <br>

`&_profile-card` - Symbol `&` značí jméno rodiče, ve kterém je prvek vnořen. Příklad: <br>
![image](https://user-images.githubusercontent.com/83949689/218592196-ca299467-7629-4d3c-801d-686ff3864e9e.png) <br>
**Pozor! V HTML musí být ovšem jako třída ".container_profile-card"**
Podtržítko je zcela volitelné, nemusí tam být, ale je to zvyklost kvůli 
[Block Element Modifier](https://www.vzhurudolu.cz/prirucka/bem)

## Příručka
https://sass-lang.com/guide

# SASS

Absolutně to samé, ale v Python verzi. Nemusíte dělat závorky a středníky, řeší se odřádkování :)
