# Internationalization

## Main process

### Marking

Cf. [https://angular.io/docs/ts/latest/cookbook/i18n.html#!#i18n-attribute](official Angular doc) for marking.

### Generate translate sources files

```npm run i18n```

### Merge translation

After translate source files completion : ```npm run i18n```

## Change language

In _main.ts_, change the following lines with new values
```
import { TRANSLATION } from './i18n/messages.fr';
...
{ provide: LOCALE_ID, useValue: 'fr' }
```