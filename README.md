# Forró-Jukebox

Ein Adventskalender mit 24 Türchen. Hinter jedem Türchen steckt ein Forró-Song auf Spotify.
Jedes Türchen öffnet sich erst an seinem Tag im Dezember 2026.

## Songs eintragen

Öffne `index.html` und suche die Liste `SONGS`. Ein Eintrag sieht so aus:

```js
13: { link: "https://open.spotify.com/track/...", artist: "Künstler", title: "Titel", note: "" },
```

- `link`: der normale Spotify-Teilen-Link des Songs
- `note`: optionaler Text unter dem Titel

## Nützliche Adressen

- `?test` öffnet alle Türchen, ohne den echten Stand zu ändern.
- `?reset` schließt alle Türchen wieder.
