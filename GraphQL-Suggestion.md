Acesso:<br>
`POST https://graphql.ghucdn.net/graphql`

```graphql
query {
  suggestions(q: "Rio de Janeiro", limit: 20) {
    total
    results {
      text
      filter
      suggestionType
    }
  }
}
```

O quer for retornado no objeto filter, pode ser usado como valor para o filter do `search`, `searchHotel`, `searchPackage`.