# Swagger Dart Code Generator - Build 3.0 Fork

This is a fork of [swagger-dart-code-generator](https://github.com/epam-cross-platform-lab/swagger-dart-code-generator) that has been upgraded to support `build ^3.0.0` for compatibility with modern Flutter packages like `stacked_generator ^2.0.0`.

## Why This Fork?

The original swagger_dart_code_generator v3.0.3 depends on `build ^2.4.2`, which causes dependency conflicts when used with packages that require `build ^3.0.0`. This fork resolves those conflicts.

## Changes from Original

- Updated `build` from 2.4.2 to ^3.0.0
- Updated `dart_style` to 3.0.1 (compatible with analyzer ^7.4.0)
- Updated `json_serializable` to 6.10.0
- Updated `build_runner` to ^2.7.0
- Added `path` as explicit dependency
- Fixed deprecated `whereNotNull` usage (replaced with `nonNulls`)

## Installation

### Using Git Dependency

Add this to your `pubspec.yaml`:

```yaml
dev_dependencies:
  swagger_dart_code_generator:
    git:
      url: https://github.com/KhalilAmor/swagger-dart-code-generator
      ref: upgrade-build-v3
```

Or use the specific tag:

```yaml
dev_dependencies:
  swagger_dart_code_generator:
    git:
      url: https://github.com/KhalilAmor/swagger-dart-code-generator
      ref: v3.1.0-build3.0
```

### Using Local Path (for testing)

If you've cloned this fork locally:

```yaml
dev_dependencies:
  swagger_dart_code_generator:
    path: /path/to/your/local/swagger-dart-code-generator
```

## Usage

The usage remains exactly the same as the original package. Follow the original documentation at:
https://pub.dev/packages/swagger_dart_code_generator

## Compatibility

This fork is compatible with:
- `build: ^3.0.0`
- `stacked_generator: ^2.0.0`
- `dart_style: 3.0.1`
- `json_serializable: 6.10.0`
- `analyzer: ^7.4.0`
- Dart SDK: >=3.0.0 <4.0.0

## Known Issues

- When using `json_serializable` with the generated code, you might see warnings about null-aware elements. These are formatting warnings in the secondary generation step and don't affect the main swagger code generation functionality.

## Contributing

To contribute to this fork:

1. Fork the repository from https://github.com/KhalilAmor/swagger-dart-code-generator
2. Create a new branch for your changes
3. Submit a pull request

## Original Repository

This is a fork of the original swagger-dart-code-generator by EPAM Cross Platform Lab:
https://github.com/epam-cross-platform-lab/swagger-dart-code-generator

All credit for the core functionality goes to the original maintainers.

## License

This fork maintains the same license as the original repository.