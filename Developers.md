A React and TypeScript app, built with Vite, served from GitHub Pages as
a PWA. It talks to the board over Web Serial.

## Run it

Needs Node 24 or newer.

```sh
npm ci
npm run dev        # http://localhost:5173; Web Serial works on localhost
npm test
npm run build      # typecheck and production build into dist/
```

In VS Code: open the folder and press F5. It starts the dev server and
opens Chrome or Edge.

## No board? The simulated board

In dev, **Simulated board** in the header connects to a simulated Helm
with live data: moving sticks, a GPS that gets a fix after a few
seconds, a failed barometer, and now and then failsafe and a lost link.
`?sim` in the URL connects at load; `?sim=live` also opens Telemetry.
The tests run against the same simulator, loaded with data captured
from a real board.

## How it talks to the board

Helm's machine interface, `cfg`: JSON lines over the serial port,
described in Helm's
[`.docs/cli.md`](https://github.com/heimdall-suite/heimdall-helm/blob/main/.docs/cli.md#machine-interface-cfg).

- **The firmware validates.** The app shows the kinds, ranges, units and
  choices the board reports, and the board's own verdict on every write.
  No limits are copied into the app, so a new setting appears without an
  app update.
- **Live values the same way:** the board lists its fields, and the
  pages lay out whatever it lists.
- **Translations by code:** the board sends short codes (`range`,
  `port_claimed`); `src/i18n/` turns them into English and Swedish.

## Layout and rules

The repo's [README](https://github.com/heimdall-suite/heimdall-configurator#layout)
describes the folders. Two rules worth knowing before changing anything:

- **Few dependencies, on purpose.** React plus three small helpers;
  shadcn components are copied in, and there's no i18n library, PWA
  plugin or test framework (Node's own runner runs the tests).
- **Work goes through issues and pull requests,** and a change in what
  Helm sends needs an issue in both repos.

CI runs typecheck, tests and build on every pull request, and deploys
`main` to GitHub Pages.
