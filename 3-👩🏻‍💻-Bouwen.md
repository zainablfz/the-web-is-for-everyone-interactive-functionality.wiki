# Table of Contents
* [Code Conventies](https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/wiki/3-%F0%9F%91%A9%F0%9F%8F%BB%E2%80%8D%F0%9F%92%BB-Bouwen#code-conventies)
* [Custom Properties](https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/wiki/3-%F0%9F%91%A9%F0%9F%8F%BB%E2%80%8D%F0%9F%92%BB-Bouwen#custom-properties)
* [Het aanmaken van de server](https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/wiki/3-%F0%9F%91%A9%F0%9F%8F%BB%E2%80%8D%F0%9F%92%BB-Bouwen#het-aanmaken-van-de-server)
* [POST-data interactie](https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/wiki/3-%F0%9F%91%A9%F0%9F%8F%BB%E2%80%8D%F0%9F%92%BB-Bouwen#post-data-interactie)
* [UI-states](https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/wiki/3-%F0%9F%91%A9%F0%9F%8F%BB%E2%80%8D%F0%9F%92%BB-Bouwen#ui-states)
* [Progressive Enhancement](https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/wiki/3-%F0%9F%91%A9%F0%9F%8F%BB%E2%80%8D%F0%9F%92%BB-Bouwen#progressive-enhancement)


# Code Conventies

Ik heb voor mezelf 5 conventies uitgekozen waaraan ik mij ga houden tijdens het bouwen van mijn website om mijn code zo overzichtelijk mogelijk te houden. 

1. Indentation
> Gebruik 2 spaces per keer en geen tabs, of een mix van beide. 

✔︎ 
```HTML
 <section>
   <h1>Voorbeeld</h1>
 </section>
```


✗ 
```HTML
 <section>
     <h1>Voorbeeld</h1>
 </section>
```

2. Remove trailing white spaces
> Geen onnodige spaties 

✔︎ 
``` HTML
 <p>Voorbeeld</p> 
```


✗ 
``` HTML
 <p>Voorbeeld </p> 
```


3. Capitalization
> Geen hoofdletters gebruiken

✔︎ 
``` HTML
<section class= "overzicht-cards">
</section>
```

✗
``` HTML
<section class= "Overzicht-Cards">
</section>
```


4. Property Name Stops

✔︎
``` CSS
h1 {
  font-weight: bold;
}
```

✗
``` CSS
h1 {
  font-weight:bold;
}
```

5. HTML Validity
> Gebruik valide HTML. 

✔︎
``` HTML
<section>
<h1>Voorbeeld</h1>
<h2>Voorbeeld</h2>
<p>Dit is een voorbeeld</p>
</section>
```


✗
``` HTML
<section>
<h2>Voorbeeld</h2>
<h1>Voorbeeld</h1>
<p>Dit is een voorbeeld</p>
</section>
```



# Custom Properties

``` CSS
:root {
  --color-bg: #f7f7f5;
  --primary-color-1: #2e2e2e;
  --secundary-color-2: #747474;
  --tertiary-color-4: #d9d9d9;
  --active-color-3: #e85340;

  --accent-color-1: #5340e8;
  --accent-color-2: #4032a5;
  --accent-color-3: #f2d930;

  --font-sans-serif: "Inter", arial, sans-serif;
  --font-serif: "Merriweather", serif;
  --border-styles: 1px solid var(--primary-color-1);
}

```

# Het aanmaken van de server 

**Setup**
* `npm install`

### Stap 1: Importeren van bestanden

``` JavaScript
import express from 'express'
import fetchJson from './helpers/fetch-json.js'

const app = express()

const redpers_url = 'https://redpers.nl/wp-json/wp/v2/posts'
const directus_url = 'https://fdnd-agency.directus.app/items/redpers_shares'
```

### Stap 2: Juiste mappen voor in de server.js

``` JavaScript

app.set('view engine', 'ejs')
app.set('views', './views')
app.set('port', process.env.PORT || 8000)
app.use(express.static('public'))
app.use(express.urlencoded({ extended: true }))

```

### Stap 3: Routes maken 

**Homepagina**

``` JavaScript
app.get('/', (request, response) => {
  fetchJson(redpers_url).then((data) => {
    fetchJson(directus_url).then((shares) => {
      // Map de data array uit wordpress, map is een soort 'loop' structuur voor arrays
      data.map((article) =>
        // Gebruik de Object.assign() functie om het aantal shares toe te voegen op het article
        // NB: Object.assign past het 'article' object
        Object.assign(article, {
          // Zoek in shares naar article.slug, koppel het aantal shares of 0 als het niet bestaat
          shares: shares.data.find(({ slug }) => slug == article.slug)?.shares || 0,
        })
      )
      response.render('index', { articles: data })
    })
  })
})

```

**Detailpagina**

``` JavaScript

app.get('/article', (request, response) => {
  response.redirect(301, '/')
})

app.get('/article/:slug', (request, response) => {
  fetchJson(`${redpers_url}?slug=${request.params.slug}`).then((data) => {
    // fetch de #shares
    response.render('article', { article: data[0] })
  })
})


```

### Stap 4: Port route geven om de server te laten draaien

``` JavaScript

app.set('port', process.env.PORT || 8081)

app.listen(app.get('port'), function () {
  console.log(`Application started on http://localhost:${app.get('port')}`)
})

```


# POST-data interactie

Ik heb voor de interactie voor het posten van data een deelbutton gemaakt, die registreert wanneer de gebruiker op deze button klikt om de link van het artikel te kopiëren. Op de homepagina op elke artikel wordt de aantal keer dat een artikel is gedeeld getoond . Dit ziet er als volgt uit: 

**Zero state**

<img width="350" alt="Scherm­afbeelding 2024-04-05 om 00 27 00" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/dc65a61b-b2bc-451c-8590-94ec2ecac360">

***

**De gebruiker klikt op de button**

<img width="334" alt="Scherm­afbeelding 2024-04-05 om 01 21 04" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/1663fc46-a1f7-4a46-932a-35ece79bad94">



***


**De gebruiker kan op de homepagina bekijken hoeveel er gedeeld is en die van hem/haar is toegevoegd**

<img width="350" alt="Scherm­afbeelding 2024-04-05 om 00 29 54" src="https://github.com/zainablfz/the-web-is-for-everyone-interactive-functionality/assets/144009548/1a172369-631e-4805-9867-c780945531f5">




### Uitleg van de code 
Voor onze interactie moeten we gebruik maken van twee API's: WordPress en Directus. Het proces hiervoor is behoorlijk ingewikkeld, maar gelukkig heeft onze docent Justus al een POST- en GET-route voor ons opgezet die we kunnen gebruiken in onze code. Hij heeft de [map functie](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/map) gebruikt om door de data te gaan en heeft ook [Object.assign()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/assign) toegepast.

``` JavaScript

app.post('/article/:slug', (request, response) => {
  fetchJson(`${directus_url}?filter[slug][_eq]=${request.params.slug}`).then(({ data }) => {
    // Doe een PATCH op directus, stuur de id mee als die er is.
    fetchJson(`${directus_url}/${data[0]?.id ? data[0].id : ''}`, {
      method: data[0]?.id ? 'PATCH' : 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        slug: request.params.slug,
        shares: data.length > 0 ? data[0].shares + 1 : 1,
      }),
    }).then((result) => {
      console.log(result)
    })
  })
  response.redirect(301, `/article/${request.params.slug}`)
})

```

* `app.post('/article/:slug', (request, response) => { ... })`: Dit definieert een POST-handler voor verzoeken naar de URL die overeenkomt met /article/:slug, waarbij :slug een variabele is die wordt gebruikt om een specifiek artikel aan te duiden.

* `fetchJson(${directus_url}?filter[slug][_eq]=${request.params.slug}).then(({ data }) => { ... })`: Deze regel roept een functie fetchJson aan om gegevens op te halen van een externe bron, waarschijnlijk een API die wordt aangeduid door directus_url. Het gebruikt een querystringparameter om te filteren op een specifieke slug die wordt meegegeven in het verzoek.

* `fetchJson(${directus_url}/${data[0]?.id ? data[0].id : ''}, { ... }).then((result) => { ... })`: Hier wordt een tweede aanroep van fetchJson gedaan, waarbij een PATCH- of POST-verzoek wordt gemaakt, afhankelijk van of er gegevens zijn opgehaald in het vorige verzoek. Het doel lijkt te zijn om gegevens naar een bepaalde URL te sturen met een JSON-body.

* `response.redirect(301, /article/${request.params.slug})`: Deze regel leidt de gebruiker om naar een andere URL, waarschijnlijk om na de POST-actie terug te gaan naar de pagina van het artikel waarop de actie is uitgevoerd.

## `Index.ejs` bestand

``` HTML
  <ul class="homepage">
    <% articles.forEach(article => { %>
    <li class="home-article">
      <img src="<%=article.jetpack_featured_media_url%>" />
      <h2><%- article.title.rendered %></h2>
      <time>
        <%= new Date(article.date).getDate() %>/<%= new
        Date(article.date).getMonth() %>/<%= new
        Date(article.date).getFullYear() %>
      </time>
      <span><%= article.shares %> keer gedeeld</span>
      <p><%- article.excerpt.rendered %></p>
      <a href="/article/<%= article.slug %>">Lees meer...</a>
    </li>
    <% }) %>
  </ul>

```

## `Article.ejs` bestand

``` HTML

  <article class="detail-article">
    <h2><%- article.title.rendered %></h2>
    <img src="<%=article.jetpack_featured_media_url%>">
      <div class="detail-article">
        <span><%= new Date(article.date).getDate() %>/<%= new Date(article.date).getMonth() %>/<%= new
      Date(article.date).getFullYear() %></span>
        <form action="/article/<%= article.slug %>" method="post">
          <input type="hidden" name="slug" value="<%= article.slug %>">
          <!-- <label for="share"><span><%= article.shares %> keer gedeeld</span></label> -->
          <button type="submit" class="deel-button" id="share"><span>Like dit artikel</span></button>
        </form>
      </div>
      
    </p>
    <%- article.content.rendered %>
  </article>

```

# UI-states 

De share button krijgt verschillende states, deze heb ik ook gehanteerd in mijn code als volgt:

``` CSS 

.deel-button:hover {
  background-color: var(--accent-color-1);
  color: white;
  transform: scale(1.05);

  & .share {
    fill: white;
  }
}

.deel-button:active {
  background-color: var(--accent-color-2);
  border: 2px solid var(--accent-color-2);
}

.deel-button:focus {
  border: 2px solid var(--active-color-3);
}

```

# Progressive Enhancement

## Eerste laag | Core functionality

Ik ben begonnen met het maken van de eerste laag, de HTML. Ik heb zo semantisch mogelijk de HTML opgezet. Dit zorgt ervoor dat de (main) content te lezen is op de website en het acceptabel is per browser/device, oftewel dat de website functioneel is en vertrouwelijk.

## Homepagina

``` HTML 
  <ul class="homepage">
    <% articles.forEach(article => { %>
    <li class="home-article">
      <img src="<%=article.jetpack_featured_media_url%>" />
      <h2><%- article.title.rendered %></h2>
      <time>
        <%= new Date(article.date).getDate() %>/<%= new
        Date(article.date).getMonth() %>/<%= new
        Date(article.date).getFullYear() %>
      </time>
      <span><%= article.shares %> keer gedeeld</span>
      <p><%- article.excerpt.rendered %></p>
      <a href="/article/<%= article.slug %>">Lees meer...</a>
    </li>
    <% }) %>
  </ul>

```

Hierbij bestaat de homepagina uit `articles` in een lijst, waarbij in de articles een `img`, `h2`, `time`, `span`, `p` en `a` element(en) in heeft. 

## Detailpagina

``` HTML 
  <a href="/">Terug naar het overzicht</a>
  <article class="detail-article">
    <h2><%- article.title.rendered %></h2>
    <img src="<%=article.jetpack_featured_media_url%>">
      <div class="detail-article">
        <span><%= new Date(article.date).getDate() %>/<%= new Date(article.date).getMonth() %>/<%= new
      Date(article.date).getFullYear() %></span>
        <form action="/article/<%= article.slug %>" method="post">
          <input type="hidden" name="slug" value="<%= article.slug %>">
          <!-- <label for="share"><span><%= article.shares %> keer gedeeld</span></label> -->
          <button type="submit" class="deel-button" id="share"><span>Deel</span><svg class="share" xmlns="http://www.w3.org/2000/svg" x="0px" y="0px" width="15" height="15" viewBox="0 0 48 48">
<path d="M 35.478516 5.9804688 A 2.0002 2.0002 0 0 0 34.085938 9.4140625 L 35.179688 10.507812 C 23.476587 10.680668 14 20.256715 14 32 A 2.0002 2.0002 0 1 0 18 32 C 18 22.427546 25.627423 14.702715 35.154297 14.517578 L 34.085938 15.585938 A 2.0002 2.0002 0 1 0 36.914062 18.414062 L 41.236328 14.091797 A 2.0002 2.0002 0 0 0 41.228516 10.900391 L 36.914062 6.5859375 A 2.0002 2.0002 0 0 0 35.478516 5.9804688 z M 12.5 6 C 8.9338464 6 6 8.9338464 6 12.5 L 6 35.5 C 6 39.066154 8.9338464 42 12.5 42 L 35.5 42 C 39.066154 42 42 39.066154 42 35.5 L 42 28 A 2.0002 2.0002 0 1 0 38 28 L 38 35.5 C 38 36.903846 36.903846 38 35.5 38 L 12.5 38 C 11.096154 38 10 36.903846 10 35.5 L 10 12.5 C 10 11.096154 11.096154 10 12.5 10 L 20 10 A 2.0002 2.0002 0 1 0 20 6 L 12.5 6 z"></path>
</svg></button>
        </form>
      </div>
      
    </p>
    <%- article.content.rendered %>
  </article>

```

Hierbij bestaat de detailpagina van een artikel uit een `h2`, `img`, `div`, `span`, een `form` met daarin een `input` en `label`, `button` met daarin een `svg` en een `p`. 

## Tweede laag | Usability

Vervolgens ben ik de basic CSS gaan toevoegen, zoals de `padding`, `margin`, `width`, etc.

## Derde laag | Enhancement

Voor de derde laag heb ik de share button enhanced met JavaScript, hierbij wordt er een classlist toegevoegd met de tekst "Gekopieerd". Dit zorgt ervoor dat de gebruiker feedback krijgt tijdens het kopiëren van de link wanneer dit gelukt is. 

``` JavaScript
document.addEventListener("DOMContentLoaded", function() {
    const copyButton = document.querySelector(".deel-button");
    const copiedButton = document.querySelector(".copied");

    copyButton.addEventListener('click', function () {
        copiedButton.classList.add("copied");
    });
});
```
