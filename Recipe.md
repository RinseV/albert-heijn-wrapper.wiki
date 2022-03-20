## Functions
```typescript
getRecipeFromId(recipeId: number, additionalRequestOptions?: AdditionalRequestOptions): Promise<RecipeModel>
```
Gets recipe belonging to given ID (if exists).

```typescript
getRecipeFromName(recipeName: string, options?: RecipeOptions, additionalRequestOptions?: AdditionalRequestOptions): Promise<RecipeQueryModel>
```
Get recipes for given recipe name.

## Parameters
### RecipeOptions
```typescript
{
  page?: number
  size?: number
  filter?: RecipeFilter
  sort?: RecipeSortOptions
}
```
Can be used to filter recipes, can also be used for basic pagination.

### RecipeFilter
```typescript
{
  oftenUsedFilter?: OftenUsedRecipeFilterOptions
  courseFilter?: CourseRecipeFilterOptions
  dishTypeFilter?: DishTypeRecipeFilterOptions
  contentFilter?: ContentRecipeFilterOptions
  wishesFilter?: WishesRecipeFilterOptions
  occasionFilter?: SpecialOccasionRecipeFilterOptions
  seasonFilter?: SeasonRecipeFilterOptions
  techniqueFilter?: TechniqueRecipeFilterOptions
  originFilter?: KitchenOriginRecipeFilterOptions
}
```
Can be used to filter on different aspects of the recipe.

## Enums
### RecipeSortOptions
```typescript
{
  Newest,
  Relevant,
  Rating,
  PrepTime
}
```
Can be used to sort results.

### OftenUsedRecipeFilterOptions
```typescript
{
  Easy,
  Fast,
  Budget,
  Slim,
  NowInMagazine
}
```

### CourseRecipeFilterOptions
```typescript
{
  Main,
  Side,
  Dessert,
  Appetizer,
  Snacks,
  Lunch,
  Pastry,
  Breakfast,
  Brunch,
  DrinkNoAlcohol
}
```

### DishTypeRecipeFilterOptions
```typescript
{
  Pasta,
  Salad,
  Rice,
  Pastry,
  Sandwich,
  Soup,
  Quiche,
  Stew,
  SauceDressing,
  Couscous
}
```

### ContentRecipeFilterOptions
```typescript
{
  Poultry,
  Meat,
  Fish,
  Shellfish,
  MeatSubstitute
}
```

### WishesRecipeFilterOptions
```typescript
{
  Vegetarian,
  LactoseFree,
  GlutenFree,
  NoMeatOrFish,
  Vegan,
  NoMeat,
  Healthy
}
```

### SpecialOccasionRecipeFilterOptions
```typescript
{
  WhatAreWeEatingToday,
  Christmas,
  Drinks,
  Easter,
  Barbeque,
  Picknick,
  Birthday,
  NewYears,
  MothersDay,
  Treat
}
```

### SeasonRecipeFilterOptions
```typescript
{
  Winter,
  Summer,
  Autumn,
  Spring
}
```

### TechniqueRecipeFilterOptions
```typescript
{
  Oven,
  Baking,
  Cooking,
  Grill,
  Wok,
  Stew,
  Frying,
  Steam,
  Poaching,
  Blanching
}
```

### KitchenOriginRecipeFilterOptions
```typescript
{
  Italian,
  Dutch,
  Asian,
  Mediterranean,
  French,
  Mexican,
  Spanish,
  American,
  Indian,
  Thai,
  English,
  MiddleEastern,
  Chinese,
  Indonesian,
  Japanese,
  SouthAmerican,
  Moroccan,
  Turkish,
  Greek,
  Scandinavian,
  Suriname,
  Vietnamese,
  Argentine,
  SouthAfrican
}
```

## Interfaces
### RecipeModel
```typescript
{
  courseTypes: unknown[]
  courses: string[]
  description: string
  favourite: boolean
  id: number
  ingredients: Ingredient[]
  kitchenAppliances: unknown[]
  maxServingsNumber: number
  minServingsNumber: number
  nutricionalValues: NutricionalValue[]
  popularityInformation: PopularityInformation
  preparationSteps: PreparationStep[]
  preparationSummary: string[]
  recipeImage: RecipeImage[]
  recipeTime: RecipeTime
  scaleServingsNumber: number
  servingType: string
  servingsNumber: number
  shoppable: boolean
  stepByStepQuality: string
  tagCloud: string[]
  tastyWith: unknown[]
  tips: unknown[]
  title: string
}
```
Return object of first function, see `src/recipe/recipeModel.ts` for more detail.

### RecipeQueryModel
```typescript
{
  content: Content[]
  filters: Filter[]
  links: Link[]
  mmiBannerUrl: string
  page: Page
  totalCount: number
}
```
Return object of second function.

### Content
```typescript
{
  cookTime: number
  id: number
  recipeImage: RecipeImage[]
  title: string
}
```
Contains the IDs of the recipes from the second function.

