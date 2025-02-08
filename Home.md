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
const products = await ah.product.search('melk');
```
Make sure to use `async`/`await` for the functions!