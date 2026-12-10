# Járn verktakar ehf. — jarnverk.is

Stöðuvefur með nokkrum síðum. Engin byggingarþrep. Hýstur á Render. Render birtir aðeins `public/`, sem `node scripts/publish.mjs` fyllir. Minnisskrár (*.md), `api/` og stillingar fara ekki á vefinn.

This is a multi-page static site. It needs no build step. It is hosted on Render, which serves only `public/` (filled by `node scripts/publish.mjs`). Notes (*.md), `api/` and config are not published. Security headers are in `render.yaml`.

Tilboðsformið opnar tölvupóstforrit gestsins með fyrirspurn til jarnverk@jarnverk.is. Síðan kallar ekki á `api/`.

The quote form opens the visitor's email program with a message to jarnverk@jarnverk.is. The site does not call `api/`.

- `/` Forsíða
- `/thjonusta/` Þjónusta
- `/verkefni/` Verkefni, falin þar til `js/projects.js` hefur staðfesta færslu
- `/verkefni/verk/` Verk, sömuleiðis falið þar til færsla er til
- `/taekjakostur/` Tækjakostur
- `/um-okkur/` Um okkur
- `/hafa-samband/` Hafa samband
