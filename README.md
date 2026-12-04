# HouseCheck NYC

A one-page property background check for NYC homes, built for buyer / agent interviews (Phase 0 validation).

**Live:** https://redwanr90.github.io/housecheck-nyc/

- **Quick check**: building facts and owner type (PLUTO), plus the recorded deed / mortgage / lien timeline (ACRIS).
- **Full report**: Quick check, plus HPD and DOB violations with coverage notes, and a tap-to-load neighborhood panel (NYPD complaints within ~250 m, FDNY calls by ZIP, recent rolling sales in the ZIP).

Address lookup uses NYC Planning GeoSearch v2. Every lookup keys off the tax lot (BBL) and building ID (BIN), never free text. All data is fetched live from the visitor's browser. There is no server, no database, and nothing is stored. The "Try an example" button falls back to a dated saved copy (owner name withheld) when city services are slow.

Public records can be incomplete or out of date. This is not legal, title, lending or financial advice.
