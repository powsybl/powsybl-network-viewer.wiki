# Dependency update

Users need to migrate their applications' dependencies to Material UI v9 :

@mui/material to 9.4.0 @mui/icons-material to 9.4.0

Since this is a major version upgrade, users should also review the Material UI v7 migration guide and update their code if they rely on APIs or behaviors that changed between MUI v7 and v9.

https://mui.com/material-ui/migration/upgrade-to-v9/

# Breaking changes

## NetworkMap component : Geographical map

Add this to your NetworkMap client :

```
/* For bundlers (Vite, webpack, esbuild, rspack, Rollup), import.meta.url
 * doesn't reliably resolve to the worker file inside the bundler's module graph,
 * so each consumer still needs a one-time setWorkerUrl() call.
 * see: https://maplibre.org/maplibre-gl-js/docs/guides/v5-to-v6-migration-guide/#setworkerurl-is-bundler-only
 */
import { setWorkerUrl } from 'maplibre-gl';
import 'maplibre-gl/dist/maplibre-gl.css';
import workerUrl from 'maplibre-gl/dist/maplibre-gl-worker.mjs?worker&url';
setWorkerUrl(workerUrl);
```
