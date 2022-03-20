### Welcome to the albert-heijn-wrapper wiki!

This package provides an easy way to interact with the [Albert Heijn](https://www.ah.nl/) API, for instructions, please visit the [main page](https://github.com/RinseV/albert-heijn-wrapper) where you can find the most important info.

If you want more detail on specific functions, I'd recommend visiting the wiki page for that object.

## Example usage
You can initialize the client as follows:
```typescript
import { AH } from 'albert-heijn-wrapper';

const ah = new AH();
```
Once created, you can use the functions as follows:
```typescript
const products = await ah.product().getProductsFromName('melk');
```
Make sure to use `async`/`await` for the functions!

## Advanced usage
The AH object can be created with some extra options:
```typescript
{
  verbose?: boolean
}
```
You can log all outgoing requests by setting `verbose` to `true`.

Every single function can also be provided with additional request options in the form of extra queries or headers. These can be added via the `additionalRequestOptions` parameter as follows:
```typescript
const products = await ah.product().getProductFromId(1, {
        query: {
            key: "value"
        },
        headers: {
            Connection: "keep-alive"
        }
    });
```
The provided queries and headers will be merged with other queries and headers needed for the request.