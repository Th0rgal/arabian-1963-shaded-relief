# arabian-1963-shaded-relief

Reproducing the **1963 USGS Geologic Map of the Arabian Peninsula (I-270 A)** as a shaded-relief print, in the style of Muir Way / VizCart / similar vintage-relief print shops.

## Source

- **Original map**: USGS Misc. Geologic Investigations Map I-270 A, *Geologic Map of the Arabian Peninsula*, compiled by G.F. Brown and others (USGS + Aramco), 1963. Scale 1:2,000,000.
- **Best free scan**: National Library of Australia, `nla.obj-2458846831` (https://nla.gov.au/nla.obj-2458846831/view). Used here as `nla.obj-2458846831-1.jpg` (5000×3489 px).
- **Projection**: Lambert Conformal Conic, standard parallels ~17° N and ~33° N.

## Pipeline

```
                NLA JPG (5k x 3.5k)
                         │
                         ▼
        step 1. georef.py  ← GCPs from graticule + coast
                         │
                         ▼
   master_basemap.png  (Lambert Conformal Conic)
                         │        ▲
                         │        │ step 2. fetch_dem.py
                         │        │   (Mapzen Terrarium tiles)
                         ▼        │
     step 3. build_hillshade.py   │
         (azimuth, altitude, z-exagg, multi-direction)
                         │
                         ▼
          relief.png  (RGBA, 8-bit, alpha-masked)
                         │
                         ▼
     step 4. composite.py  ← original JPG layered on top
                         │
                         ▼
        final render  (paper / print)
```

## Layout

- `scripts/` — the pipeline
- `nla.obj-2458846831-1.jpg` — input scan (not committed)
- `out/` — generated artifacts (not committed)
- `data/` — DEM tiles (not committed)

## License

The 1963 USGS map is in the public domain (US Government work). The NLA's JPG reproduction is shared under their access policy. Code in this repo is MIT.
