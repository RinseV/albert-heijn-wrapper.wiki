## Functions
```typescript
getProductFromId(productId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<SingleProductModel>
```
Gets product from product ID (if exists).

```typescript
getProductsFromName(productName: string, options?: ProductOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<ProductQueryModel>
```
Gets list of products for given product name.

## Parameters
### ProductOptions
```typescript
{
  page?: number
  size?: number
  filter?: ProductFilter
  sort?: ProductSortOptions
  categoryId?: number
}
```
Can be supplied to `getProductsFromName` to filter on products, can also be used for basic pagination.

### ProductFilter
```typescript
{
  brand?: string
  type?: number
  property?: ProductPropertyFilter[]
  bonus?: boolean
}
```
Can be used to filter on brand (supply the name of the brand), type (internal ID), property (see enums) and whether the product is in the bonus.

## Enums
### ProductSortOptions
```typescript
{
  Relevant,
  PriceDesc,
  PriceAsc,
  NutriScore
}
```
Can be used to sort products.

### ProductPropertyFilter
```typescript
{
  Organic,
  PriceFavorite,
  New,
  BulkSize,
  Freezer,
  Conscious,
  Ecological,
  Etos,
  Fairtrade,
  PureHonest,
  Kids,
  EggFree,
  GlutenFree,
  LactoseFree,
  LupineFree,
  MilkFree,
  MustardFree,
  NutFree,
  PeanutFree,
  ShellfishFree,
  CeleryFree,
  SesameFree,
  SoyFree,
  SulfiteFree,
  FishFree,
  LowSugarDiet,
  LowFatDiet,
  LowSaltDiet,
  Vegan,
  Vegetarian
}
```
All options to filter products on, can combine them in `ProductFilter`'s `property`.

## Interfaces
### SingleProductModel
```typescript
{
  disclaimerText: string
  productCard: ProductModel
  productId: number
  properties: Properties
  tradeItem: TradeItem
}
```
Return object of first function

### ProductModel
```typescript
{
  availableOnline: boolean
  brand: string
  descriptionFull: string
  descriptionHighlights: string
  extraDescriptions: unknown[]
  hqId: number
  images: Image[]
  isBonus: boolean
  isInfiniteBonus: boolean
  isOrderable: boolean
  isPreviouslyBought: boolean
  isSample: boolean
  isSponsored: boolean
  isStapelBonus: boolean
  isVirtualBundle: boolean
  mainCategory: string
  nix18: boolean
  nutriscore: string
  orderAvailabilityStatus: string
  priceBeforeBonus: number
  properties?: Properties
  propertyIcons: string[]
  salesUnitSize: string
  shopType: string
  subCategory: string
  subCategoryId?: number
  title: string
  unitPriceDescription: string
  webshopId: number
}
```
Contains all product information, see `src/product/productModel.ts` for more detail.

### ProductQueryModel
```typescript
{
  configuration: Configuration
  filters: Filter[]
  links: Links
  page: Page
  products: ProductModel[]
  sortOn: string
}
```
Return object of second function, see `src/product/productQueryModel.ts` for more detail.