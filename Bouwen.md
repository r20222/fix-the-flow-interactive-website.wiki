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