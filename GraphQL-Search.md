# Search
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
    # Sort: PRICE, SCORE
    # Sort Order: ASC, DESC
    search(q: "Rio de Janeiro", pagination: { limit: 20, page: 1, sort: PRICE, sortOrder: ASC }, filters: {
      # Nome do filtro é o mesmo do retorno; cities, productType ... 
      productType: { 
        values: ["product_type_hospedagem"]
        # Operador pode ser; OR, AND, NOT
        operator: OR
      }
    })
}
```

## Exemplo completo

```graphql
query {
  search(q: "Rio de Janeiro", pagination: { limit: 20, page: 1 }) {
    pagination {
      count
      current
      hasNext
    }
    filters {
      productType {
        label
        filter
        count
      }
      cities {
        label
        filter
        count
      }
    }
    meta {
      count
      query
      countWithAvailability
      countHotel
      countTicket
      countPackage
    }
    results {
      id
      sku
      name
      url
      category
      description
      smallDescription
      isAvailable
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
