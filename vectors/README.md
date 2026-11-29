# Vectors

`lomboksql-vectors-v1.json` adalah kontrak uji lintas bahasa untuk LombokSQL.

- SHA-256: `30cf2472581e0fa1652a4f4911daff87bd91b0a85583aa1160d54ac4aa9fd6a3` (harus sama dengan `docs/SPEC_LombokSQL_v0.1.0.md`).
- Dibangkitkan oleh `scripts/gen-vectors.mjs`. Grup `golden`: ekspektasi PostgreSQL ditulis tangan, dialek lain diturunkan oleh transformasi string, sintaks yang berbeda ditulis tangan. Grup `generated-regression`: ekspektasi dari kompiler TypeScript dan dikonfirmasi port Rust.
- Setiap port yang diklaim MUST menjalankan seluruh kasus.
