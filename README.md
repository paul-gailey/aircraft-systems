# Aircraft systems in 3D

An interactive explainer of the engine, icing, fuel, electrical and instrument systems on a Cessna 152, Pilatus PC-12 NG and Airbus A220-300. A see-through 3D model sits beside a flat drawing that turns with it, and each system can be switched into a failed state.

Live at https://gailey.dev/aircraft/

A study aid, not a flying reference.

## Run it locally

    npm install
    npm run dev

Then open http://localhost:8787/aircraft/

## Deploy

Cloudflare builds and deploys every push to `main`. The page is one file, `public/index.html`, with no build step. `wrangler.jsonc` sets the address.
