# Aircraft systems in 3D

Interactive 3D models showing the engine, icing, fuel, electrical and instrument systems of different aircraft. A flat drawing beside the 3D model turns with it, and each system can be shown working normally or with a fault.

Aircraft so far: Cessna 152, Pilatus PC-12 NG and Airbus A220-300. To add one, add an entry to `CRAFT` in `public/index.html` and it will appear in the picker.

Live at https://gailey.dev/aircraft/

For study only, not for flying.

## Run it locally

    npm install
    npm run dev

Then open http://localhost:8787/aircraft/

## Deploy

Cloudflare builds and deploys every push to `main`. The page is one file, `public/index.html`, with no build step. `wrangler.jsonc` sets the address.
