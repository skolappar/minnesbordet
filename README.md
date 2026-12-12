# Minnesbordet

Minnesbordet is a learning app for children on [Skolappar](https://www.skolappar.org).

## Play it

**https://minnesbordet.skolappar.org/** – free, no account, works on a tablet, a phone and a computer.
In the catalogue: https://www.skolappar.org/app/minnesbordet

> Kotten dukar bordet med bär, svampar och kottar. Titta noga, sedan läggs en filt över och en sak försvinner. Kommer du ihåg vilken? Ett minnesspel som tränar arbetsminne, uppmärksamhet och ord för saker.

## About Skolappar

[Skolappar](https://www.skolappar.org) (formerly skolappar.com) is a free catalogue of learning apps for
children, made by parents who build apps for their own children with their AI agents. The apps are open
source: free to play, free to share and free to build on.

## Build your own

Connect your AI agent (Claude, ChatGPT, Hermes, Cursor …) to **`https://www.skolappar.org/mcp`**. It gets the
build guide, ready-made starters, Kotten the mascot and the checks, and it submits the finished app for review.

Publish the app wherever you like:

- **[Shipholm](https://shipholm.com)** is made for it – your agent publishes in one step, a push to `main` is
  the deploy, it runs in Europe and small apps are free. It also gives the app recorded Swedish voices,
  pictures in Skolappar's style and AI of its own.
- **Vercel, Netlify** or any other web host works just as well – Skolappar only needs a public https address.

## About this app

Ett litet minnesspel för barn 4–7 år, med Kotten vid bordet.

Kotten dukar ett bord med 3–6 saker (äpple, svamp, blåbär, grankotte, sten, blomma,
löv, ekollon). Barnet tittar, en filt prasslar in över bordet, och en sak försvinner.
När filten dras bort ligger en streckad fläck kvar där saken låg — barnet minns vilken
sak det var och lägger tillbaka den från brickan med tre kort.

Sex rundor (3 → 6 saker), en stjärna per rätt svar, sedan fest där alla åtta sakerna
ligger på bordet och kan flyttas fritt. Ingen förlust, inga minuspoäng, ingen tid.

## Filer

| fil | vad |
|---|---|
| `index.html` | sidan, canvas + script |
| `app.js` | hela spelet (ritning, minneslogik, pekdon, testkrok `window.__mb`) |
| `kotten.js` | maskoten (från `verktyg/kotten/`) |
| `sma-ljud.js` | tyst pet när en yta inte svarar med ljud |
| `ljud/roster.txt` | meningarna som spelas in |
| `ljud/lines.js` | mening → mp3 (genererad av `verktyg/rost.py`) |
| `sw.js` | offline-cache (`kotten-minnesbordet-v1`) |
| `larare.html` | lärarsida med Lgr22-koppling |

## Testkrok

```js
__mb.start()      // börja spelet
__mb.snabb()      // hoppa över "titta"-fasen
__mb.state()      // fas, runda, borta-typ, bricka, stjärnor, alla sakers position
__mb.bricka()     // korten med x/y/r
__mb.tillTom(i)   // lägg bricka i på den tomma fläcken
__mb.fest()       // hoppa till festen
```

## Det här tränar spelet

Arbetsminne: hålla kvar en bild medan skärmen förändras, och sedan plocka fram den
ur minnet när frågan ställs. Klassikern "vad fattas?" på en bricka, gjord som en lek
med filt. Innehållet (meningar, beröm, festtext) är AI-skrivet när spelet byggdes och
ligger som data i `app.js`; inga AI-anrop sker när barnet spelar.

## License

MIT – free to use, share and change. See [LICENSE](LICENSE).
