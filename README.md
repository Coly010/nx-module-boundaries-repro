# @nx/enforce-module-boundaries Repro

Using a non-buildable library in an application produces an ESLint error:
```
Buildable libraries cannot import or export from non-buildable libraries  @nx/enforce-module-boundaries
```

This can be seen in `apps/acme/src/app/nx-welcome.tsx`

## Repro

1. `npm install`
2. `npx nx lint acme`
