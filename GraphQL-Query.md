# Querys

```graphql
type Query {
  suggestions(
    q: String!
    limit: Int
    productType: SuggestionProductType
  ): SuggestionPayload

  search(
    q: String
    filters: SearchInputFilters
    pagination: SearchInputPagination
    checkin: Date
    checkout: Date
  ): Search

  searchHotel(
    q: String
    filters: SearchHotelInputFilters
    pagination: SearchInputPagination
    checkin: Date
    checkout: Date
  ): SearchHotel

  searchPackage(
    q: String
    filters: SearchPackageInputFilters
    pagination: SearchInputPagination
  ): SearchPackage
  
  searchTicket(
    q: String
    filters: SearchTicketInputFilters
    pagination: SearchInputPagination
  ): SearchTicket
}
```