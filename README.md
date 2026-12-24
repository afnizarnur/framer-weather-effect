<div align="center">
  <img src=".github/icon.svg" width="90" alt="">
  <h1>Weather Effect</h1>
  <p>Falling snow behind a chat screen, made with Framer.</p>
</div>

## Install

It was made in Framer Classic, which has been retired, but it still opens in a browser:

```bash
python3 -m http.server 8000
```

Then go to `http://localhost:8000`.

> [!NOTE]
> In today's browsers the chat screen shows, but the snow doesn't start.

## Use

The snow is a small class you can reuse in another Framer Classic prototype. Give it a canvas, the number of flakes, their size and their speed:

```coffee
snow = new SnowEffect(canvas, 500, 1, .8)
snow.togglePlay()
snow.adjust("count", 200)
```

## Develop

The prototype is in `app.coffee`. The `framer` folder holds the Framer files it needs to run.

## License

© [Afnizar Nur Ghifari](https://afnizarnur.com)
