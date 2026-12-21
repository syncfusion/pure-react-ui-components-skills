# Registering Syncfusion React license keys

Register your Syncfusion license key once in your application so the Range Navigator (and other Syncfusion components) render without trial or licensing notices. The `RangeNavigator` itself calls `preRender('rangenavigator')` from `@syncfusion/react-base` on mount and, when a license banner element (`.e-license-banner`) exists in the document, clones it into the component root.

## Prerequisites

1. A valid Syncfusion license (trial, paid, or community).
2. A license key generated from your Syncfusion account for the matching version.
3. Access to your application entry point.

Never commit real keys to source control, tests, logs, or docs.

## Choose one method

1. Code registration (recommended): register in the app entry point.
2. CLI activation (CI/CD or no code changes).

Do not mix methods.

## Code registration

Add the call before any Syncfusion component renders. Entry points: Vite `main.tsx`; Next.js `app/layout.tsx` or a client entry; Create React App `src/index.tsx`; Remix `root.tsx`.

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

### Environment variable (recommended)

```tsx
import { registerLicense } from '@syncfusion/react-base';

const licenseKey = import.meta.env.VITE_SYNCFUSION_LICENSE;
if (!licenseKey) {
  console.warn('Syncfusion license key not found in environment variables');
} else {
  registerLicense(licenseKey);
}
```

Keep the value in your existing `.env` file (development only) and add that file to `.gitignore`:

```text
VITE_SYNCFUSION_LICENSE=your-license-key-here
```

For other bundlers use their client-exposed variable convention (for example `NEXT_PUBLIC_` in Next.js). Anything exposed to the browser is visible to users, which is normal for client license keys.

## CLI registration

### Option 1: license file

Create `syncfusion-license.txt` in the project root containing only the key, add it to `.gitignore`, and run:

```bash
npx syncfusion-react-license activate
```

Expected output: `License message: (INFO) Syncfusion License imported successfully.` Then remove the cache and restart:

```bash
rm -r node_modules/.cache
npm run dev
```

### Option 2: environment variable (CI/CD)

Set `SYNCFUSION_LICENSE`, restart the terminal or IDE, then run `npx syncfusion-react-license activate`.

```bash
export SYNCFUSION_LICENSE="your-license-key-here"
npx syncfusion-react-license activate
```

On Windows CMD use `setx SYNCFUSION_LICENSE "your-license-key-here"`.

Use only one of the two CLI options.

## Scope

| Scenario | Approach | Modify |
|---|---|---|
| Development, small teams | Code registration | Entry point only |
| Production | Code registration plus env vars | Entry point and `.env` |
| CI/CD | CLI plus environment variable | System environment only |
| No code changes locally | CLI plus license file | `syncfusion-license.txt` and `.gitignore` |

## Troubleshooting

- The banner persists: confirm the key is for the installed version and not expired, and that `registerLicense` runs before the first render.
- Delete `node_modules/.cache` after CLI activation.
- Check for typos or extra whitespace in the key.
- Clear the browser cache and rebuild after changes.
- Keys for one major version do not work for another; regenerate after upgrading.

## See also

- [getting-started.md](./getting-started.md)
- [troubleshooting.md](./troubleshooting.md)
