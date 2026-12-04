# CESVI

## Backend

La aplicación incluye funciones serverless en `api/`, compatibles con Vercel y con el cliente de `src/lib/api.ts`.

Endpoints disponibles:

- `GET /api/cases/:caseId`
- `GET /api/cases/:caseId/scenes`
- `POST /api/cases/:caseId/scenes` con `{ "name": string, "order": number }`
- `PATCH /api/scenes/:sceneId` con `{ "name": string }`
- `DELETE /api/scenes/:sceneId`
- `POST /api/ai/chat` con `{ "message": string, "context": object, "stream": boolean }`

El almacenamiento actual es una semilla en memoria para que el flujo funcione inmediatamente en desarrollo y preview. En producción, las instancias serverless no garantizan persistencia entre invocaciones; el siguiente paso de infraestructura es conectar `api/_store.ts` a PostgreSQL, Redis o Vercel KV manteniendo estos mismos contratos.

Para desplegar frontend y API:

```bash
npm install
npm run build
vercel deploy
```

## Chatbot con el modelo CESVI

`POST /api/ai/chat` usa el modelo propio cuando existe `CESVI_MODEL_URL` (ver `.env.example` y `model/README.md`);
sin esa variable responde con el texto de prueba original. `GET /api/ai/model-check` verifica la conexión con el modelo.
`npm run dev` sirve también `/api` en local (middleware en `vite.config.ts`), no hace falta `vercel dev`.

## Reproducción de escenas, mapa y dictamen

- Cada escena guarda la posición de V1 y V2 (`src/lib/scenes.ts`). Mueve los autos con la escena seleccionada y pulsa ▶ para ver la animación entre escenas; la línea punteada muestra la trayectoria.
- El selector de mapa (esquina superior derecha del mapa) alterna Calles / Satélite / Google (con `VITE_GOOGLE_MAPS_API_KEY`).
- **Exportar informe** abre el formulario del dictamen, que se autocompleta con la entrevista del chatbot y genera un PDF formal (`src/lib/dictamen.ts`). Los textos fijos de metodología y reservas (`METODOLOGIA`, `RESERVAS`) deben sustituirse por los oficiales de CESVI.

## Exportar el caso a Unity (JSON)

El botón **Exportar Unity (JSON)** (barra superior; también aparece en el chat al terminar la entrevista) descarga `EXP-xxxx-simulacion-unity.json`, que se carga en Unity para la simulación 3D.

- **Formato:** el de `unity/ejemplos_json/sample_collision.json` (claves `metadata`, `escena`, `vehiculos`, `elementos_estaticos`, `registro_impactos`). Los scripts de Unity están en `unity/` y la guía en `docs/GUIA_IMPLEMENTACION_JSON_CESVI.md`.
- **De dónde salen los datos** (`src/lib/unityFromScenes.ts`): escena "Aproximación" = posición inicial; escenas intermedias = trayectoria; escena "Impacto" = tiempo y lugar del choque; escena "Posición final" = dónde quedan los vehículos. Velocidades, superficie y tipo de choque salen de la entrevista del chatbot.
- **Origen de coordenadas:** el punto de impacto del mapa es el (0,0,0) de Unity.
- **Qué se estima:** si falta un dato (velocidad, posición final, tipo de choque, superficie) se usa un valor por defecto y queda anotado en `metadata.aviso`; la app también lo avisa al exportar. Un vehículo con 0 km/h se exporta detenido.
- **Pruebas:** `npm test` (valida el JSON con las mismas reglas que `SimulationData.Validate()` de Unity).
