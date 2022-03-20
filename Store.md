## Functions
```typescript
getStoresFromLocation(latitude: number, longitude: number, maxResults?: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<StoreQueryModel>
```
Returns stores closest to the given location (sorted by distance ascending).

```typescript
getClosestStoreFromLocation(latitude: number, longitude: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<StoreModel>
```
Returns closest store to the given location.

## Interfaces
### StoreQueryModel
```typescript
{
  data: StoreData
}
```
Return object of first function.

### StoreData
```typescript
{
  stores: Stores
}
```

### Stores
```typescript
{
  result: StoreModel[]
}
```

### StoreModel
```typescript
{
  address: Address
  geoLocation: GeoLocation
  id: number
  openingDays: OpeningDay[]
  phone: string
  storeType: 'XL' | 'REGULAR' | 'TOGO'
}
```
Return object of second function, contains all store data. See `src/store/storeModel.ts` for more details.