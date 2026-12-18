
# PHPUnit Testing Lab

**Automated Testing | Software Quality | PHP Engineering**

An educational PHP laboratory focused on automated software testing,
quality assurance and reliable software architecture.

## Objectives

- Unit testing with PHPUnit.
- Integration testing.
- Mocks, stubs and test doubles.
- Assertions and exception testing.
- Data providers and edge cases.
- Code coverage analysis.
- Continuous Integration with GitHub Actions.

## Requirements

- PHP 8.3+
- Composer 2.x
- PHPUnit 11.5+
- Xdebug (for code coverage)

## Installation

```bash
composer install
```

## Running Tests

Run all tests:

```bash
composer test
```

Run unit tests:

```bash
composer test:unit
```

Run integration tests:

```bash
composer test:integration
```

Generate coverage:

```bash
composer test:coverage
```

## Project Structure

```text
src/          Application source code
tests/        Automated tests
docs/         Technical documentation
.github/      CI/CD workflows
```

## License

MIT License.
