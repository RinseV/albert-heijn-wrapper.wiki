## Functions
```typescript
search(query: string, params?: RecipeSearchParams): Promise<RecipeSearchResult>
```
Search recipes for the given query.

```typescript
get(id: number, params?: RecipeParams): Promise<Recipe>
```
Get recipe from ID.