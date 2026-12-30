# relay-pkg-sync

> A GitHub App built with [Probot](https://github.com/probot/probot) that Automatically updates downstream repositories when an upstream npm library publishes a new release.

## Setup

```sh
# Install dependencies
pnpm install

# Compile
pnpm build

# Run the bot
pnpm start
```

## Docker

```sh
# 1. Build container
docker build -t relay-pkg-sync .

# 2. Start container
docker run -e APP_ID=<app-id> -e PRIVATE_KEY=<pem-value> relay-pkg-sync
```

## Contributing

If you have suggestions for how relay-pkg-sync could be improved, or want to report a bug, open an issue! We'd love all and any contributions.

For more, check out the [Contributing Guide](CONTRIBUTING.md).

## License

[ISC](LICENSE) © 2026 Chris Anatalio
