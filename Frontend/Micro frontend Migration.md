![[Pasted image 20260426192209.png]]
# Microfrontend — What It Actually Is
**One big app broken into independently deployable UI slices, each owned by a different team/stack, composed at runtime.**

Classic monolith SPA has a single build, a single deploy, and a single team bottleneck. Microfrontend flips that — the browser assembles the page from multiple independently deployed JS bundles at runtime, the same way [[Microservices|microservices]] do on the backend.

The critical enabler in 2024 is **Webpack 5 Module Federation** — it lets one app (`host/shell`) dynamically import components from another deployed app (`remote`) at runtime, sharing framework instances to avoid loading React/Angular twice.

# The Migration Strategy — Strangler Fig Pattern
![[Pasted image 20260426192401.png]]
## Phase 1 — Setup: Shell + Module Federation

This is the **highest-risk phase** because you're restructuring the build without any visible feature change. Get this wrong and everything downstream breaks.
### Step 1: Convert existing Angular app to the Shell (Host)
```bash
# Add Module Federation plugin to existing Angular app
npm install @angular-architects/module-federation
ng add @angular-architects/module-federation --project shell --port 4200 --type host
```

This generates `webpack.config.js` in your Angular project. You now configure it:
```javascript
// shell/webpack.config.js
const { shareAll, withModuleFederationPlugin } = require('@angular-architects/module-federation/webpack');

module.exports = withModuleFederationPlugin({
  remotes: {
    // Key = import alias, Value = deployed URL + exposed module name
    "react-dashboard": "react_dashboard@http://localhost:4201/remoteEntry.js",
    "react-settings":  "react_settings@http://localhost:4202/remoteEntry.js",
  },
  shared: {
    ...shareAll({ singleton: true, strictVersion: true, requiredVersion: 'auto' }),
  },
});
```

### Step 2: Create first React Remote
```bash
# Bootstrap React remote with Vite + Module Federation
npm create vite@latest react-dashboard -- --template react-ts
npm install @originjs/vite-plugin-federation
```
```javascript
// react-dashboard/vite.config.ts
import federation from '@originjs/vite-plugin-federation';

export default {
  plugins: [
    react(),
    federation({
      name: 'react_dashboard',
      filename: 'remoteEntry.js',
      exposes: {
        './Dashboard': './src/Dashboard.tsx',  // What shell can import
      },
      shared: ['react', 'react-dom'],           // Avoid loading React twice
    }),
  ],
  build: { target: 'esnext' },
};
```
### Step 3: Load React Remote lazily in Angular Router
```typescript
// shell/src/app/app-routing.module.ts
const routes: Routes = [
  {
    path: 'legacy',
    loadChildren: () => import('./angular-feature/angular-feature.module')
                          .then(m => m.AngularFeatureModule),
  },
  {
    path: 'dashboard',
    component: ReactWrapperComponent,  // Bridge component — see below
  },
];
```

### Step 4: The Angular ↔ React Bridge Component
```typescript
// shell/src/app/react-wrapper/react-wrapper.component.ts
import { Component, OnInit, OnDestroy, ElementRef, ViewChild } from '@angular/core';

@Component({
  selector: 'app-react-wrapper',
  template: `<div #container></div>`,
})
export class ReactWrapperComponent implements OnInit, OnDestroy {
  @ViewChild('container', { static: true }) containerRef!: ElementRef;
  private root: any;

  async ngOnInit() {
    // Dynamic import — only loaded when route is hit
    const { Dashboard } = await import('react_dashboard/Dashboard');
    const { createRoot }  = await import('react-dom/client');
    const { createElement } = await import('react');

    this.root = createRoot(this.containerRef.nativeElement);
    this.root.render(createElement(Dashboard, {
      // Pass Angular services as props — keep the interface thin
      authToken: this.authService.getToken(),
    }));
  }

  ngOnDestroy() {
    this.root?.unmount();  // Clean React tree on Angular route leave
  }
}
```

## Shared Kernel — The Contract Between Frameworks
The trickiest design decision. Both Angular and React remotes need: auth state, [[Feature flags|feature flags]], API base URL, user preferences. Use a **framework-agnostic event bus** and shared store.

``` javascript
// shared-kernel/src/index.ts  — published as an npm package or symlinked monorepo pkg

export const eventBus = {
  emit: (event: string, payload: unknown) =>
    window.dispatchEvent(new CustomEvent(`mfe:${event}`, { detail: payload })),

  on: (event: string, handler: (payload: unknown) => void) => {
    const listener = (e: Event) => handler((e as CustomEvent).detail);
    window.addEventListener(`mfe:${event}`, listener);
    return () => window.removeEventListener(`mfe:${event}`, listener);  // cleanup fn
  },
};

// Auth token — read by both Angular services and React hooks
export const authStore = {
  getToken: () => sessionStorage.getItem('mfe_token'),
  setToken: (t: string) => {
    sessionStorage.setItem('mfe_token', t);
    eventBus.emit('auth:tokenRefresh', { token: t });
  },
};
```

``` javascript
// react-dashboard/src/hooks/useAuth.ts
import { authStore, eventBus } from '@myapp/shared-kernel';

export function useAuth() {
  const [token, setToken] = useState(authStore.getToken());

  useEffect(() => {
    return eventBus.on('auth:tokenRefresh', ({ token }: any) => setToken(token));
  }, []);

  return token;
}
```

## Key Risks and How to Mitigate Them

|Risk|Problem|Mitigation|
|---|---|---|
|**Duplicate React**|Shell and remote each bundle React → two instances, hooks break|`shared: ['react', 'react-dom']` in MF config + `singleton: true`|
|**CSS leakage**|Angular global styles bleed into React subtree|CSS Modules or `@layer` in React; Shadow DOM as last resort|
|**Route ownership ambiguity**|Who owns `/dashboard`?|Shell owns all route registration. Remotes never navigate directly — use `eventBus.emit('nav:push', '/path')`|
|**Auth token timing**|React mounts before Angular auth resolves|Shell waits for auth guard to resolve before mounting React wrapper|
|**TypeScript contracts**|Angular and React out of sync on shared types|`shared-kernel` package owns all DTO/interface types; both import from it|
|**Bundle size**|Each remote ships its own heavy deps|`shared:` in MF config for common deps; track with `webpack-bundle-analyzer`|
|**CORS on remoteEntry.js**|Remote JS blocked in production|All remotes need CORS headers on `remoteEntry.js` + `*.js` chunks|

## Monorepo Structure (Recommended)

```
myapp/
├── apps/
│   ├── shell/                  ← Angular host (existing app, modified)
│   ├── react-dashboard/        ← React remote #1
│   ├── react-settings/         ← React remote #2
│   └── react-auth/             ← React remote #3
├── libs/
│   ├── shared-kernel/          ← Framework-agnostic: eventBus, auth, types
│   ├── ui-tokens/              ← Design tokens (CSS vars, shared between both)
│   └── api-client/             ← Generated OpenAPI client, shared
├── nx.json / turbo.json        ← Build orchestration
└── package.json
```

Use **Nx** or **Turborepo**. Both handle incremental builds and task caching — critical when you have 3-4 apps building independently in CI.

## Interview Takeaway

**Microfrontend migration = [[Strangler Fig]] via Module Federation: shell owns routing, remotes expose components, shared kernel owns cross-cutting state — migrate route-by-route with feature flags, never big-bang.**
