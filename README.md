# Audit Assembler

Browser form for writing manual reproducibility audits. It exports `audit.md` with `yaml finding` blocks. Drafts stay in localStorage.

Live at https://404simon.github.io/audit-assembler/.

## Development

```bash
pnpm install
pnpm dev
pnpm typecheck && pnpm lint
pnpm build      # static export in out/
pnpm test:e2e   # against the live site, override with AUDIT_E2E_BASE_URL
```

Pushes to `main` deploy to GitHub Pages.

## License

[MIT](LICENSE). Cite it with [CITATION.cff](CITATION.cff). Quotes from audited papers and code in `lib/examples/` belong to their authors and are not covered.
