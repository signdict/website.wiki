We offer a [GraphQL](https://www.graphql.com/) based API for SignDict. You can explore the API [here](https://signdict.org/graphql-api/graphiql) and play around with it. 

An example query to search for all words containing "Zug":

```graphql
{
  search(word: "Zug") {
    text
    type
    url
    currentVideo {
      videoUrl
      license
      user {
        name
      }
    }
  }
}
```

If you use the API please make sure to respect the license of the videos and display it next to the video. A link back to the page on SignDict would be great, too.