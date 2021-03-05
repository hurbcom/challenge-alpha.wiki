## Suggestion

```graphql
enum SuggestionProductType {
  HOTEL
  PACKAGE
  TICKET
}

interface Suggestion {
  text: String!
  filter: String!
  suggestionType: String!
}

type SuggestionPayload {
  results: [Suggestion!]!
  total: Int!
}
```

## Search

```graphql
enum SearchFilterOperator {
  OR
  AND
  NOT
}

input SearchInputTermFilter {
  values: [String]!
  operator: SearchFilterOperator!
}

input SearchInputFilters {
  cities: SearchInputTermFilter
  states: SearchInputTermFilter
  countries: SearchInputTermFilter
  stars: SearchInputTermFilter
  productType: SearchInputTermFilter
  sku: SearchInputTermFilter
}

type SearchFilters {
  cities: [SearchTermFilter]
  states: [SearchTermFilter]
  countries: [SearchTermFilter]
  stars: [SearchTermFilter]
  productType: [SearchTermFilter]
  sku: [SearchTermFilter]
}

type Search {
  filters: SearchFilters
  results: [SearchResultItem!]
  meta: SearchMeta!
  pagination: SearchPagination
}

input SearchInputPagination {
  page: PositiveInt
  limit: PositiveInt
  sort: SearchInputSort
  sortOrder: SearchInputSortOrder
}

enum SearchInputSort {
  SCORE
  PRICE
}

enum SearchInputSortOrder {
  ASC
  DESC
}
```