# MoneyForward to YNAB Sync

Sync your MoneyForward transactions to YNAB (You Need A Budget) with automatic payee and category mapping.

## Features

- 📤 Import MoneyForward CSV exports
- 🔄 Automatic account, payee, and category mapping
- 🔒 Secure YNAB API token storage
- 🌐 English and Japanese language support
- 📱 Responsive design for mobile and desktop

## Tech Stack

- **Frontend**: React, Vite, TypeScript, TailwindCSS, Zustand
- **Backend**: Hono, Cloudflare Workers, D1, KV
- **Testing**: Vitest, Playwright, Storybook

For detailed architecture decisions, see [docs/adr/](docs/adr/).

## Quick Start

```bash
# Install dependencies
bun install

# Start development servers
bun run dev

# Run tests
bun test
```

## Documentation

- [Architecture Decision Records](docs/adr/)
- [API Documentation](docs/api/)
- [Development Guide](docs/guides/local-development.md)

## License

MIT
