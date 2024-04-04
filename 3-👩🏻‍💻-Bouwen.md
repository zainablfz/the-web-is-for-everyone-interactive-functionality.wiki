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


# UI-states 

# Progressive Enhancement