# Contributing

Thanks for your interest in the Interactive Solar System. Bug reports, data
corrections, and small improvements are all welcome.

## Running locally

You need Node.js and npm. Then:

```bash
npm install
npm run dev
```

Open the local URL Vite prints in your browser.

## Before opening a pull request

- Run the test suite and make sure it passes:

  ```bash
  npm test
  ```

- Check that the production build succeeds:

  ```bash
  npm run build
  ```

- Test your change on both desktop and a narrow mobile viewport, since the
  interface adapts to portrait phones.
- Keep the Indonesian and English interface text in sync when you add or
  change user-facing strings.
- For astronomy data changes (moon counts, orbital elements, event dates),
  link the source you used in the pull request description so the numbers can
  be verified.

## Reporting issues

When reporting a bug, include your browser and device, the steps to reproduce
it, and a screenshot if the problem is visual. For wrong data, include the
correct value and where you found it.
