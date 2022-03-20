## Functions
```typescript
getCurrentBonus(additionalRequestOptions?: AdditionalRequestOptions): Promise<BonusModel>
```
Return current bonus sections.

```typescript
getBonusSection(sectionId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<BonusSectionModel>
```
Returns bonus sections and products from section ID.

```typescript
getBonusSectionFromDate(date: Date, additionalRequestOptions?: AdditionalRequestOptions): Promise<BonusSectionModel>
```
Returns bonus sections and products for given date.

```typescript
getProductsFromSegment(options: BonusSegmentOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<BonusSegmentModel>
```
Returns bonus groups and list of products for the bonus group for the given section ID.

## Parameters
### BonusSegmentOptions
```typescript
{
  segmentId: number
  date?: Date
  includeActivatableDiscount?: boolean
}
```
Options to find products for segments by.

## Interfaces
### BonusModel
```typescript
{
  periods: Period[];
}
```
Return object of first function.

### Period
```typescript
{
  bonusEndDate: string
  bonusFolderUrl: string
  bonusStartDate: string
  mmiBanner2Url: string
  mmiBannerUrl: string
  urlMetadataList: UrlMetadataList[]
}
```
Information about the bonus.

### UrlMetadataList
```typescript
{
  bonusType: string
  count: number
  description: string
  images: Image[]
  url: string
}
```
Information about the different bonus sections.

### BonusSectionModel
```typescript
{
  bonusGroupOrProducts: BonusGroupOrProduct[]
  sectionDescription: string
  sectionImage: Image[]
  sectionType: string
}
```
Return object of 2nd and 3rd functions.

### BonusGroupOrProduct
```typescript
{
  bonusGroup?: BonusGroup
  product?: ProductModel
}
```
Contains either a bonus group or a product that belongs to the bonus section.

### BonusGroup
```typescript
{
  bonusEndDate: string
  bonusPeriodDescription: string
  bonusStartDate: string
  bonusType: string
  category: string
  discountDescription: string
  exampleForPrice: number
  exampleFromPrice: number
  exampleHasListPrice: boolean
  extraDescriptions: unknown[]
  future: boolean
  id: string
  images: Image[]
  isStapelBonus: boolean
  promotionType: string
  salesUnitSize: string
  segmentDescription: string
  segmentId: number
  segmentType: string
  shopType: string
  subtitle: string
}
```
Information about the bonus group.

### BonusSegmentModel
```typescript
{
  ...BonusGroup
  offerId: number
  offerStartDate: string
  products: ProductModel[]
}
```
Contains all keys from `BonusGroup` as well as additional products, return object of 4th function.