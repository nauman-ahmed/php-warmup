# php-warmup

A small, tested PHP 8 example: a made-up **home contents insurance (Hausrat) premium calculator**, written in plain PHP with Composer and PHPUnit, no framework.

I built it to learn modern PHP coming from TypeScript and Python. The same logic is used inside a Symfony API in [quote-api](https://github.com/nauman-ahmed/quote-api).

## What it shows

- `declare(strict_types=1)`, typed properties, `final readonly` classes
- Constructor property promotion and named arguments
- A backed enum (`CoverageType`) with `match`
- A value object that validates itself (`QuoteRequest`): an invalid request can't exist
- Money stored as **integer cents**, never floats
- An interface (`PremiumCalculator`) with one implementation: the Strategy pattern
- PHPUnit tests with data providers for boundary cases and exception tests

## Pricing rule (made up)

```
monthly premium = base price × coverage factor × age factor × deductible discount
coverage: basic 1.0 · comfort 1.3 · premium 1.6
age:      < 25 → 1.2 · 25–59 → 1.0 · 60+ → 1.1
deductible: 0 € → 1.0 · 150 € → 0.9 · 300 € → 0.8
```

## Run it

Requires PHP 8.3+ and Composer.

```bash
composer install
composer test
```

## Structure

```
src/
├── CoverageType.php               enum + price factors
├── QuoteRequest.php               validated customer input
├── Quote.php                      the result (cents, formatted, toArray)
├── PremiumCalculator.php          interface
└── HouseholdPremiumCalculator.php pricing rules
tests/
├── HouseholdPremiumCalculatorTest.php
└── QuoteRequestTest.php
```
