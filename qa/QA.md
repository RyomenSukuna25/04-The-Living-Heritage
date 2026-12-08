# V5 QA — Chromium

The self-contained HTML was loaded into Chromium via Playwright set_content (in-memory). No physical devices or direct file/localhost navigation were tested. Browser results for each width are in v5-browser-results.json.

- Layout, loaded image checks, no document horizontal overflow and no uncaught browser errors: 1920, 1440, 1280, 1024, 768, 430, 390, 360 and 320 pixels.
- At 1440, 768, 390 and 320: chapter selection updates folio image and chapter number; pause and next controls; 40 mosaic tiles; alternate artwork selection; replay and click ripple; exclusive programme accordion; gallery modal; mobile navigation where applicable.
- Additional desktop check: automatic opening finishes; automatic timeline advances; all mosaic tiles update on selection; pointer-driven tile depth responds.
- Touch-emulated 390: chapter tap and mosaic tap verified. Reduced-motion 390: opening bypass, static artwork selection and hidden replay button verified.
- Section screenshots captured at 1440, 768 and 390; desktop motion and switch screenshots captured. Reviewed desktop journey, mosaic and motion, plus mobile journey. Screenshots may include fixed navigation because they were captured at a scroll position.
- Previous V4 optical passage, canvas painting, finale and other unchanged sections remain in source; no complete motion regression or physical device tests in V5.
- Authentic logo and original founder photograph remain unavailable; all previously documented illustrative artwork and provisional copy limitations remain.
