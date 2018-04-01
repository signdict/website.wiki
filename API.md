We offer a [GraphQL](https://www.graphql.com/) based API for SignDict. You can explore the API [here](https://signdict.org/graphql-api/graphiql) and play around with it. 

An example query to search for all words containing "Zug":

```graphql
{
  search(word: "Zug") {
    id
    text
    type
    currentVideo {
      videoUrl
      license
      copyright
      originalHref
      user {
        name
      }
    }
  }
}
```

If you use the API please make sure to respect the license of the videos and display it next to the video.
For example with a link like this: 

```html
<a href='#{video.originalHref}'>#{video.copyright}</a> under 
<a href='https://creativecommons.org/licenses/#{video.license}'>#{video.license}</a>
```
Pease do not hotlink the content on the CDN, copy it and serve it with your own CDN. A link back to the page on SignDict would be great, too. 

# Entries

An entry contains of some metadata like `text` and `type` and the videos attached to it. You will find the currently highest voted video in `currentVideo` and all other videos in the `videos` attribute.

Questions? Ask them [in our Gitter chat](https://gitter.im/signdict/Lobby).
