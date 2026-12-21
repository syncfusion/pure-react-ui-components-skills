# Registering Syncfusion React License Keys for Sankey

Register a Syncfusion license key so `@syncfusion/react-sankey` does not show a licensing notice. `Sankey` calls `preRender('sankey')` from `@syncfusion/react-base` on mount, which performs the license check.

## Prerequisites

- A valid Syncfusion license (trial, paid, or community) and a generated key for your Syncfusion version.
- Access to the application entry point.

## Choose one method

1. Code registration (recommended): call `registerLicense` before any Syncfusion component renders.
2. CLI activation (CI/CD or no code changes): `npx syncfusion-react-license activate`.

Use one method per project.

## Code registration

Entry points: Vite `main.tsx`; Next.js `app/layout.tsx` (or a client module imported there) or `pages/_app.tsx`; Create React App `src/index.tsx`; Remix `root.tsx`.

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { registerLicense } from '@syncfusion/react-base';
import App from './App';

registerLicense('Replace your generated license key here');

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

### From an environment variable (Vite)

```tsx
import { registerLicense } from '@syncfusion/react-base';

const licenseKey = import.meta.env.VITE_SYNCFUSION_LICENSE;
if (!licenseKey) {
  console.warn('Syncfusion license key not found in environment variables');
} else {
  registerLicense(licenseKey);
}
```

`.env` (development only, never committed):

```
VITE_SYNCFUSION_LICENSE=your-license-key-here
```

For Next.js use `process.env.NEXT_PUBLIC_SYNCFUSION_LICENSE`.

## CLI activation

With a license file:

```
# syncfusion-license.txt (project root, add to .gitignore)
your-license-key-here
```

```bash
npx syncfusion-react-license activate
rm -r node_modules/.cache
npm run dev
```

With an environment variable (CI/CD):

```bash
export SYNCFUSION_LICENSE="your-license-key-here"   # Linux/macOS
# setx SYNCFUSION_LICENSE "your-license-key-here"   # Windows CMD
npx syncfusion-react-license activate
```

Expected output: `License message: (INFO) Syncfusion License imported successfully.`

## Troubleshooting

| Problem | Check |
| --- | --- |
| Notice still shows | `registerLicense` runs before the first render; the key matches your package version and has not expired |
| Key not found | Typos, wrong version, inactive license |
| Activation fails | `SYNCFUSION_LICENSE` set and terminal restarted; file permissions on `syncfusion-license.txt` |
| Stale behavior after CLI activation | Delete `node_modules/.cache` and restart |

## Security rules

- Never commit real keys. Use `.gitignore` for license files and CI secret storage for pipelines.
- Never paste keys into code samples, issues, or logs.
- Verify git history for accidental keys before pushing.

## See also

- [getting-started.md](./getting-started.md)
- [troubleshooting.md](./troubleshooting.md)
