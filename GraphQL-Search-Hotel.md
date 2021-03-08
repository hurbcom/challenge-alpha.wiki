# Search Hotel
Acesso:<br>
`POST https://graphql.ghucdn.net/graphql`

## Query
```graphql
# Sem filtro
query {
    # Sort: PRICE, SCORE
    # Sort Order: ASC, DESC
    search(q: "Rio de Janeiro", pagination: { limit: 20, page: 1, sort: PRICE, sortOrder: ASC })
}

# Com filtro
query {
    searchHotel(filters: {
      sku: { 
        values: ["JNP-JP072571-0-0-0-0-0-0"]
        operator: OR
      }
  })
}
```

## Exemplo completo

```graphql
query {
  searchHotel(filters: {
      # Nome do filtro é o mesmo do retorno; cities, productType ... 
      sku: { 
        values: ["JNP-JP072571-0-0-0-0-0-0"]
        operator: OR
      }
  }) {
    results {
      sku
      name
      url
      stars
      isAvailable
      huFreeCancellation
      description
      price {
        currency
        amount
        originalAmount
        taxes {
          originalAmount
          originalCurrency
        }
      }
      address {
        city
        state
        country
        geoLocation {
          lat
          lon
        }
      }
      tags {
        label
        slug
      }
      gallery(limit: 10) {
        # Quality: LOW, MEDIUM, HIGH
        # Resolution: LOW, LOWER, ORIGINAL
        url(quality: HIGH, resolution: ORIGINAL)
        description
      }
      amenities(limit: 10) {
        name
        category
      }
    }
  }
}
```
