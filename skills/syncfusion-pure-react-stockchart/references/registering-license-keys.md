# Registering Syncfusion License Keys

Register a Syncfusion license key once at application startup, before any Syncfusion component renders, to remove the license notice. `@syncfusion/react-stockchart` uses the same `registerLicense` function as the other Syncfusion React packages. It comes from `@syncfusion/react-base`, which is already a dependency of the stock chart package.

Never put a real key in source control, examples, tests or logs. The snippets below use placeholders.

Note: this repository (`src/`, `samples/`, `spec/`) does not call `registerLicense` itself. The import pattern below follows the Syncfusion React Chart skill and `@syncfusion/react-base`. Verify the export exists in your installed version of `@syncfusion/react-base`.

## Choose one method

| Method | Use when |
|---|---|
| Code registration | Normal application. Recommended |
| CLI activation | CI/CD or builds where you do not want to touch code |

Use one method only.

## Code registration

Add the call in the existing entry point, before the first render:

| Framework | Entry point |
|---|---|
| Vite, React | `src/main.tsx` |
| Create React App | `src/index.tsx` |
| Next.js | `app/layout.tsx` or `pages/_app.tsx` (client side) |
| Remix | `root.tsx` |

```tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { registerLicense } from '@syncfusion/react-base';
import App from './App';

// Registering Syncfusion license key
registerLicense('Replace your generated license key here');

createRoot(document.getElementById('root')!).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

### Read the key from an environment variable

```tsx
import { registerLicense } from '@syncfusion/react-base';

const licenseKey: string | undefined = import.meta.env.VITE_SYNCFUSION_LICENSE;
if (!licenseKey) {
  console.warn('Syncfusion license key not found in environment variables');
} else {
  registerLicense(licenseKey);
}
```

In `.env` (local only, keep it out of version control):

```
VITE_SYNCFUSION_LICENSE=your-license-key-here
```

Other bundlers expose environment variables differently (for example `process.env.REACT_APP_...` or `process.env.NEXT_PUBLIC_...`). Note that any key bundled into client code is visible in the browser.

## CLI activation

Option A, license file:

1. Create `syncfusion-license.txt` in the project root containing only the key, and add it to `.gitignore`.
2. Run `npx syncfusion-react-license activate`.
3. Expected message: `License message: (INFO) Syncfusion License imported successfully.`
4. Clear the cache and restart: `rm -r node_modules/.cache`, then start the app.

Option B, environment variable (CI/CD): set `SYNCFUSION_LICENSE` in the environment, then run `npx syncfusion-react-license activate` from the project root and clear the cache as above.

Do not combine option A and option B.

## Order of imports with the Stock Chart

Register before the `StockChart` renders. Registration at the entry point, above `createRoot(...).render(...)`, satisfies this. Registering inside a component body runs on every render and is not needed.

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| License notice still shows | Key not registered before first render, or key not valid for the installed version | Move the call to the top of the entry point; generate a key for the same major version |
| `registerLicense` is not exported | Older `@syncfusion/react-base` | Update the package |
| Key undefined at runtime | Env variable not prefixed for the bundler, or `.env` not reloaded | Use the bundler prefix and restart the dev server |
| Works locally, fails in CI | Env variable not set in CI | Set `SYNCFUSION_LICENSE` in the pipeline and run the activate command |

## See also

- [troubleshooting.md](troubleshooting.md)
- [getting-started.md](getting-started.md)
