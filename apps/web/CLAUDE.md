# Web app

## Testing

Vitest (test files: `*.spec.ts` in `src/`). No Angular component/DOM tests yet — no TestBed, no jsdom. Mostly pure logic; the exception is `dict-store.service.spec.ts`, which drives the real IndexedDB layer against `fake-indexeddb` (`import 'fake-indexeddb/auto'`, then a fresh `new IDBFactory()` per test). Services with no constructor dependencies are instantiated directly with `new`.
