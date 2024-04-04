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

### Uitleg van de code 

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