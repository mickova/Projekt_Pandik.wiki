# Jak používat Twig a jak vyvíjet frontend 

### Poznámka
Kvůli githubu mají všechny html tagy na začátku před "<" mezeru, jinak to nešlo, tak bacha na kopírování
Css vkládejte do složky public/css
Javascript do složky public/js

## Info
Twig je templatovací systém a proto může být občas zrádný. <br>
Základ všeho vašeho vývoje je <b> NEPŘEPISUJTE ZÁVORKY A ŽÁDNÝ TWIG KÓD </b>. Vážně. Všechny tyto závorky tam jsou z důvodu backendu a generují template nebo vkládají proměnné. Pracujte klidně těsně okolo nic, ale nemažte je nebo je neupravujte.

## Import CSS
CSS se importuje trochu jinak kvůli symfony cestám. <br>
<code> < link href="{{ asset('css/layout.css') }}" rel="stylesheet"/> </code>

Cesta <code> asset("css/layout.css") </code> odkazuje na soubor public/css/layout.css. Do té házejte všechen JS a SCSS / CSS. (Pro ty, kteří SCSS neznají, mohu doučit, je to zjednodušené a jednoduché psaní csska)

## Import JS

JS se také importuje trochu jinak <br>
<code>< script src="{{asset('js/js.js') }}"/> </code>

Cesta <code> {{asset('js/js.js')}} </code> odkazuje do složky <code> public/js</code> na soubor <code> public/js/js.js </code>

## Import knihoven třetích stran

Import zůstává stejný. Prostě link s href odkazující na internet

<code> < link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@3.3.7/dist/css/bootstrap.min.css" integrity="sha384-BVYiiSIFeK1dGmJRAkycuHAHRg32OmUcww7on3RYdg4Va+PmSTsz/K68vbdEjh4u" crossorigin="anonymous"/> </code>

## Formuláře

Symfony/Form generuje vlastní formuláře, proto je trochu těžší je upravovat, protože v HTML nejsou vidět. Místo toho vidíte <br>
<code> {{ form_start(RegisterForm) }} {{ form_end(RegisterForm) }}</code>

Pokud se ale podíváte v prohlížeči do F12, tak uvidíte formulář s atributem name. Ten můžete v cssku upravit. <br>
https://www.w3schools.com/css/css_attribute_selectors.asp