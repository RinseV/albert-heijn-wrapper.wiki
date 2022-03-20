## Function
```typescript
getProductCategories(additionalRequestOptions?: AdditionalRequestOptions): Promise<CategoryModel[]>
```
Returns all product categories.

```typescript
getProductSubCategories(categoryId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<SubCategoryModel[]>
```
Returns all product subcategories belonging to a category.

## Interfaces
### CategoryModel
```typescript
{
  id: number
  images: Image[]
  name: string
  nix18: boolean
  slugifiedName: string
}
```
Return object of first function.

### SubCategoryModel
```typescript
{
  children: CategoryModel[]
  parent: CategoryModel
}
```
Return object of second function.