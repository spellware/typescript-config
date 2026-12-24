# SpellWare TypeScript Config

This package holds SpellWare's TypeScript configuration for easy installation and syncing changes across projects.

## Live Version

This package is currently published. [View the `npm` page](https://www.npmjs.com/package/@spellware/typescript-config).

## Installation

To install this package, run the following command:

```bash
npm i @spellware/typescript-config typescript
```

## Compatibility

This package is compatible with TypeScript 7.

## Usage

To use this package, add the following to your `tsconfig.json` file:

```json
{
  "extends": "@spellware/typescript-config",
  "compilerOptions": {
    "rootDir": "./src",
    "outDir": "./prod"
  }
}
```

You may set `rootDir` and `outDir` to any directory in your project you'd like. This package does not set them by default, due to incompatibilities with some package managers.

## Migrating from `@nhcarrigan/typescript-config`

This package was previously published as `@nhcarrigan/typescript-config`. To migrate, replace that package with `@spellware/typescript-config` in your `package.json` and in the `extends` field of your `tsconfig.json`. The compiler options carry over from `@nhcarrigan/typescript-config` 6.0.0.

## Feedback and Bugs

If you have feedback or a bug report, please [open an issue](https://github.com/spellware/typescript-config/issues). To report a security vulnerability, follow our [security policy](SECURITY.md) instead.

## Contributing

If you would like to contribute to the project, you may open a pull request containing your proposed changes and we will review it as soon as we are able! Please review our [contributing guidelines](CONTRIBUTING.md) first. Every commit must be signed, and contributions are assigned to SpellWare under the licence.

## Code of Conduct

Before interacting with our community, please read our [Code of Conduct](CODE_OF_CONDUCT.md).

## License

This software is licensed under the [SpellWare Licence](https://docs.spellware.dev/legal/license/). It is proprietary and source-visible, not open source. You may install and use the unmodified package in any project, including a commercial one. You may not modify it except to prepare a contribution, or re-host it.

Copyright held by SpellWare.

## Contact

We may be contacted through our [Chat Server](https://chat.spellware.dev) or via email at `contact@spellware.dev`.
