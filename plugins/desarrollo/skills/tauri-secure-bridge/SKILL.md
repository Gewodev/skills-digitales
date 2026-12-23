---
name: tauri-secure-bridge
description: 'Write secure Tauri 2.x commands and IPC bridges between React frontend and Rust backend. Triggers on: new tauri command, tauri invoke, IPC, rust backend, tauri plugin, expose command to frontend, tauri security, capability, bridge frontend backend, tauri api.'
compatibility: Requiere Rust y Tauri 2 para compilar
---

> **Requisitos:** Rust y Tauri 2 para compilar. Si falta algo en este entorno, dilo, haz la parte que no lo necesita y explica cómo completarla. No simules resultados.

# Tauri Secure Bridge (v2)

Rules for any code crossing the JS/Rust boundary.

## Frontend → Rust (`invoke`)

- Commands are public API: validate every arg in Rust before use
  (type + range + path canonicalization). Never trust the renderer.
- No command takes free-form paths: resolve against an allowlisted base
  (`app_data_dir`, a configured repo root) and reject `..` escapes.
- No command returns secrets, full env, or raw DB rows with PII.
- Use `#[command]` + explicit `CommandArgs` struct, not positional soup.

## Rust → Frontend (events)

- Emit events with typed payload structs; serialize only needed fields.
- Never emit tokens, cookies, or decrypted content.

## Capability/permissions

- Declare the minimum scopes in `capabilities/*.json`; no blanket
  `fs:allow-*` or `shell:allow-execute` on the main window.
- `shell` commands: literal arg allowlists only, never `$ARG` passthrough.

## Pattern (copy-adapt)

```rust
#[derive(Deserialize)]
struct OpenFileArgs { name: String }

#[command]
async fn open_file(args: OpenFileArgs, app: AppHandle) -> Result<String, String> {
    let safe = args.name.trim();
    if safe.is_empty() || safe.contains("..") || safe.contains('\\') {
        return Err("invalid name".into());
    }
    let base = app.path().app_data_dir().map_err(|e| e.to_string())?;
    let p = base.join(safe);
    fs::read_to_string(&p).await.map_err(|e| e.to_string())
}
```

```ts
const content = await invoke<string>("open_file", { name: "notes.txt" });
```

## Verify before done

- `cargo check` (or `cargo clippy -- -D warnings`) in `src-tauri/` passes.
- `tauri dev` starts; the command round-trips once from the frontend.
- No scope wider than the feature needs.
