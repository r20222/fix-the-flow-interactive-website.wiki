## Bouwen:

### Favicon:

Ik heb een favicon toegevoegd. Dit is een klein plaatje naast de titel van je websitepagina bovenin de browser. Dit heb ik kunnen maken door de volgende code toe te voegen in de head van mijn HTML:

```HTML
<link rel="shortcut icon" href="assets/favicon.ico.png">
```

### Javascript:

Voor deze opdracht heb ik voor het eerst Javascript gebruikt. Bekijk mijn volgende JavaScript code:

```JS
let button = document.querySelector('.logbook button');
let weekOverview = document.querySelector('.logbook div');
let tabButtons = document.querySelectorAll('.logbook li button');
button.addEventListener('click', openLogboek);
function openLogboek(){
    weekOverview.classList.toggle('active');
    tabButtons.forEach(function(tabButton) {
        if(tabButton.tabIndex == "-1"){
            tabButton.tabIndex="0";
        }
        else {
            tabButton.tabIndex="-1";
        }
    })
}
```

Ik heb 3 variabelen gemaakt. De eerste variabel let button selecteerd een knop binnen logboek. De variabel let weekOverview is de div binnen logbook die de inhoud aangeeft als je op de knop zou drukken. En de variabel let tabButtons geeft de dagen knoppen aan binnen de knop van weekoverzicht. 

Door een addEventListener toe te voegen met click wordt de functie openLogboek in gang gezet. Door een toggle te gebruiken kan een class worden toegevoegd en worden weggehaald bij een element in de HTML. In dit geval geef ik de `class='active'` aan de `div` binnen het logboek. In de CSS heb ik de volgende code gegeven aan de div zonder class='active', let hier vooral op de `max-height` en de `opacity`:

```CSS
.logbook div{
    max-height:0px;
    background-color: var(--geel);
    display:flex;
    transition: opacity 0.5s linear 0.3s, max-height 1.5s;
    overflow:hidden;
    opacity:0;
}
```

En deze CSS code heeft de div als de class='active' is toegevoegd:

```CSS
.logbook div.active{
    max-height:2000px;
    opacity:1;
}
```
Deze `class='active'` overruled de waarden die staan in `.logbook div` met de waarden `max-height` en `opacity`. Hierdoor zakken de andere knoppen weg en komt het weekoverzicht te voorschijn.

Verder ben ik bezig geweest om alle buttons tabbaar te maken met de tab knop. Als ik nu ging tabben, ging de computer ook alle dag knoppen langs als ze verborgen waren. Dit wil ik niet, daarom heb ik in de `HTML` de waarde `tabindex="-1"` toegevoegd aan de dag knoppen. Hierdoor zijn ze niet meer tabbaar. Maar ik wil juist wel dat ze te tabben zijn als het weekoverzicht zichtbaar en uitgeklapt is. Hier heb ik `JavaScript` voor gebruikt. Met de variabel let `tabButtons` en daarin in `querySelectorAll` te zetten selecteer ik alle dagknoppen. Daarna heb ik een soort loop gemaakt met een functie erin die een if/else statement heeft. Door `forEach` te gebruiken gaat deze elke button af, en kijkt die of die `tabindex -1` heeft. Als dat zo is veranderd het die in 0 en andersom. Daardoor worden ze tabbaar als het is uitgeklapt en niet meer tabbaar als het is ingeklapt.

### button:focus

Ik heb button:focus meerdere keren uitgeprobeerd, maar dit werkt niet. Ik heb uitgevonden dat je de button wel kan focussen als je de button een class geeft, en dat je dan die class selecteerd in de CSS ipv het button element. Bekijk de code hieronder:

```CSS
.info-buttons:focus{
    background-color:var(--lichtblauw);
    color:white;
    outline: 5px solid black;
}
```

### Logboek alle knoppen uitklappen

Ik wil graag dat alle knoppen uitklapbaar worden. Dit kan gemaakt worden met JavaScript. Gelukkig heb ik hierbij hulp gehad van de docent. Eerst heb ik in de HTML inhoud gegeven zodat er iets is uit te klappen bij de 2e knop. Hierna heb ik in de JavaScript de volgende code gebruikt:
```JS
const buttons = document.querySelectorAll('.button-accordion');
```
Door de All toe te voegen selecteerd deze variabel alle 3 de knoppen. Daarna moet er iets worden gekoppeld aan elk van deze knoppen, dit kan met forEach te gebruiken. We hebben de volgende functie geschreven:
```JS
buttons.forEach(button => {
    // console.log(button)
    button.addEventListener('click', openLogbookSection, false);
})
```

Door console.log te gebruiken kan je steeds controleren of je op de goede weg zit. Uit dit stukje code kan je lezen dat als er op een van de buttons geklikt wordt dat de functie openLogbookSection in gang gezet wordt. (Ik snap nog niet wat false inhoud.)

Hieronder de code in de function:

```JS
function openLogbookSection(event){
    console.log(event) 
    const panel = event.target.nextElementSibling;
    
    panel.classList.toggle('active');

    tabButtons.forEach(function(tabButton) {
        if(tabButton.tabIndex == "-1"){
            tabButton.tabIndex="0";
        }
        else {
            tabButton.tabIndex="-1";
        }
    })
}
```
Door console.log te gebruiken kan je in de inspector in de console zien dat als je klikt op de button dat het een pointer event is. Als je deze in de console uitklap zie je een target staan:
![image](https://user-images.githubusercontent.com/101579892/207847176-fe26338c-1e36-4daf-92e7-4757bfa2321a.png)
Het target is hier de button waar op geklikt is.
`nextElementSibling` Selecteerd de eerste sibling na de target. `panel.classList.toggle('active');` Geeft daarom de class active aan de div die wordt uitgeklapt. Hierdoor wordt deze dus uitgeklapt.

### button img

Het was nog even een probleem dat het plaatje van de pijl klikbaar was waarna er niks gebeurt omdat deze niet is gekoppeld aan de JavaScript. Dit kan worden opgelost door deze img een `pointer-events: none;` te geven.




### JS img switch on click

Ik heb een vraag over Javascript. Ik ben bezig met het maken van een logboek voor Vini Mini. In het logboek heb ik 3 buttons met op elke button een img van een pijl omlaag, ik wil dat als ik een button aanklik dat de pijl veranderd naar een pijl omhoog. Ik heb nu deze Javascript code geschreven waardoor alle 3 de pijlen veranderen als je klikt, maar ik wil dat alleen de pijl veranderd van de specifieke knop die je aandrukt.

```JS
const buttons = document.querySelectorAll('.button-accordion');
const tabButtons = document.querySelectorAll('.button-day');
let arrowDown = document.querySelectorAll('.arrow-down')

buttons.forEach(button => {
    button.addEventListener('click', openLogbookSection, false);
})

function openLogbookSection(event){

    const panel = event.target.nextElementSibling;
    panel.classList.toggle('active');
    
    arrowDown.forEach(down =>{
        if (down.src.match("assets/arrow-down.svg")) {
            down.src = "assets/arrow-up.svg";
        }
        else if(down.src.match("assets/arrow-up.svg")) {
            down.src = "assets/arrow-down.svg";
        }
    })
}
```

### Het is gelukt om dit te maken!! :)

Uiteindelijk lukte het om te maken met behulp van toggle. Ik had een class aangemaakt die ik toe wilde voegen aan de img van het pijltje. In de class staat dat de img 180 graden omgedraaid moet worden. Bekijk hieronder mijn code:

```JS
const transform = event.target.firstElementChild;
transform.classList.toggle('arrow-transform');
```
```CSS
.arrow-transform{
    transform:rotate(180deg);
}
```

door eerst vanalles uit te proberen met console.log kon ik in de console zien of ik de img getarget had. Daarna was het makkelijk om aan elkaar te koppelen:)


### In en uitklappen

Ik wilde in JS maken dat als een button word aangeklikt dat de andere knoppen automatisch worden ingeklapt. Ik vond dit heel lastig om te maken, ik kon een hele tijd niet vinden hoe ik dit moest maken, uiteindelijk is dit wel gelukt door middel van if/if else. Ik weet zeker dat er een veel makkelijkere manier moet zijn om dit effect te bereiken, dat zou ik wel graag willen weten. Bekijk de code hieronder:

```JS
   const btn1 = document.getElementById('button1');
    const btn2 = document.getElementById('button2');
    const btn3 = document.getElementById('button3');
    const arrow1 = document.getElementById('arrow1');
    const arrow2 = document.getElementById('arrow2');
    const arrow3 = document.getElementById('arrow3');
    const panel = event.target.nextElementSibling;
    
if(panel == btn1){
    btn1.classList.toggle('active');
    arrow1.classList.toggle('arrow-transform')
    arrow2.classList.remove('arrow-transform')
    arrow3.classList.remove('arrow-transform')
    btn2.classList.remove('active');
    btn3.classList.remove('active');
} else if (panel == btn2){
    btn2.classList.toggle('active');
    arrow2.classList.toggle('arrow-transform')
    arrow1.classList.remove('arrow-transform')
    arrow3.classList.remove('arrow-transform')
    btn1.classList.remove('active');
    btn3.classList.remove('active');
} else if (panel == btn3){
    btn3.classList.toggle('active');
    arrow3.classList.toggle('arrow-transform')
    arrow1.classList.remove('arrow-transform')
    arrow2.classList.remove('arrow-transform')
    btn1.classList.remove('active');
    btn2.classList.remove('active');
}

```

Wat ik in deze code eigenlijk zeg is dat als je geklikt hebt op bijv. de eerste button dat de `class="active"` automatisch wordt verwijderd bij de andere buttons en wordt toegevoegd aan de geklikte button. Ik heb ditzelfde idee toegepast op de pijltjes die moeten omdraaien.


### Pijlen netjes links uitgelijnt

Eerst dacht ik dat ik dit met flexbox moest maken, maar uiteindelijk heb ik het gemaakt door `margin-left:auto;` toe te voegen aan de `img`.
verder heeft de button wel `display:flex;` en `justify-content:flex-start;` maar door deze `margin-left:auto;` toe te voegen komen de pijlen netjes rechts te staan. :)

### Height: fit-content;

Ik had een probleem waarbij ik bij het maken van de desktopversie als ik het logboek en de kalender naast elkaar wilde hebben, er een groot geel vlak onder het logboek kwam te staan. Dit heb ik na heel lang zoeken en van alles te proberen weten te verhelpen door het logboek in de originele mobile-first mode een `height: fit-content;` te geven.

### mobile first kalender dagen geel

Ik heb dankzij JavaScript kunnen maken dat de dagen die een taak hebben een gele kleur kunnen geven. Bekijk de volgende code:

```JS
let tdp = document.querySelectorAll('td');

tdp.forEach(function(td){
    if(td.firstElementChild){
        td.classList.add('yellow-mark-calender');
    }
});
```
Eerst heb ik een variabel gemaakt die alle `td` elementen selecteert. Daarna geeft ik die met `forEach` een functie die controleerd of de td een child element heeft, dit is met `firstElementChild`, daarna geef ik deze td de class die een gele achtergrond kleur geeft. Wat ik nog niet begrijp is dat wanneer ik ipv `firstElementChild` `firstChild` gebruik dat alle td's geel worden... wat is hier het verschil????
