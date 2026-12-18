# pndg-test-copilot

Aplikasi ini menggunakan [Elysia](https://elysiajs.com/) dan Bun.

## Menjalankan aplikasi

```sh
bun install
bun run dev
```

Server berjalan di `http://localhost:3000`.

## GitHub Pages

Workflow GitHub Actions menerbitkan `index.html` setiap kali ada push ke `main`.
Aktifkan **Settings → Pages → Build and deployment → Source: GitHub Actions** untuk mengizinkan deploy.

GitHub Pages hanya menyajikan file statis; server Elysia di `src/index.ts` perlu di-host terpisah.