### Import management

TypeScript Hero can manage your imports. It is capable of:

- Remove unused imports and sort the remaining ones by alphabet
- Do organize the imports when a document is saved
  - Organizing used module paths by default, sorted lexicographically. An option lets you use first
    import specifier/alias instead, in natural-language order.

#### Import groups

The import groups setting allows you to order all your imports as you may want. The settings is an array of elements.
An element can either be a string (with a certain keyword or a regex like string) or an object that contains an
identifier (with a certain keyword or a regex like string) and a sort order. The order you enter those objects / string
does matter since it is used to define the import groups.

An example (complex) could be:

```json
[
    "Plains",
    "/@angular/",
    {
        "identifier": "/Foo[1-9]Bar/",
        "order": "desc"
    },
    "Workspace",
    {
        "identifier": "Remaining",
        "order": "desc"
    }
]
```

##### Keyword imports

- `Modules` : contains all imports from modules (npm etc) `import ... from 'vscode';`
- `Plains` : contains all string only imports `import 'reflect-metadata';`
- `Workspace` : contains all local project files `import ... from '../server';`
- `Remaining` : contains all imports that are not matched by other import groups

(_hint_: The `Remaining` group is added implicitly as the last import group if not added specifically)

The default is as follows:

```json
[
    "Plains",
    "Modules",
    "Workspace"
]
```

For everybody that just wants all imports ordered in asc or desc, just overwrite the default with:

For all imports sorted asc:
```json
[]
```

For all imports sorted desc:
```json
[
    {
        "identifier": "Remaining",
        "order": "desc"
    }
]
```

##### Regex imports

The regex import group contains a regex string. Let's say you want to group all your `@angular` namespaced imports together
in one group you'd use `/@angular/` as "identifier" (either in the object when you want to change the order or just
the plain regex since default order is `asc`).

(_hint_: only the name of the library is matched against the regex)

```json
[
    "/@angular/"
]
```

The setting above would create two groups: one with all @angular imports another with all other imports.

```typescript
import {http} from '@angular/http';
import {component} from '@angular/core';

import 'reflect-metadata';
import {Server} from './server';
```

### Code outline view

This view is below your file explorer. It displays a code outline of your actually opened typescript or typescript-react
file. If you switch your actual editor, the new file is parsed and shown. When you expand classes and imports, you'll
see what's in them. If you click on an element, the editor will jump to the location of the element.

By now, only typescript / typescript-react is supported. Maybe this will wander in it's own extension to support
more languages than those two.
