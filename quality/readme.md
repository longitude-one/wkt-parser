# Some tips to use quality tools

## PHP Linters: Php-CS-Fixer and PHP-Stan 

```bash
docker compose run --rm app COMMAND
```
Example:
```bash
docker compose run --rm app composer install --working-dir=quality/php-cs-fixer
```

## Php-cs-fixer

To install PHP-CS-Fixer, run this command:
```bash
docker compose run --rm app composer update --working-dir=quality/php-cs-fixer
```

To test all files:
```bash
docker compose run --rm app quality/php-cs-fixer/vendor/bin/php-cs-fixer fix --config=quality/php-cs-fixer/.php-cs-fixer.php --dry-run --allow-risky=yes
```
To fix all files:
```bash
docker compose run --rm app quality/php-cs-fixer/vendor/bin/php-cs-fixer fix --config=quality/php-cs-fixer/.php-cs-fixer.php --allow-risky=yes
```

## PhpStan

To install PHP-Stan, run this command:

```bash
docker compose run --rm app composer update --working-dir=quality/php-stan
```

To test files:
```bash
docker compose run --rm app quality/php-stan/vendor/bin/phpstan analyse --configuration=quality/php-stan/php-stan.neon lib tests --error-format=table --no-progress --no-interaction --no-ansi --level=9 --memory-limit=256M
```

To add a file at exception baseline:
```bash
docker compose run --rm app quality/php-stan/vendor/bin/phpstan analyse --configuration=quality/php-stan/php-stan.neon lib tests --error-format=table --no-progress --no-interaction --no-ansi --level=9 --memory-limit=256M --generate-baseline quality/php-stan/phpstan-baseline.neon
```

## PHP Mess Detector

Install PHPMD from the repository root with PHP 8.5, the version used by CI.

```bash
composer update --working-dir=quality/php-mess-detector
```

Run the same analyses as CI.

```bash
./quality/php-mess-detector/vendor/bin/phpmd analyze lib --ruleset quality/php-mess-detector/ruleset.yml --format text
./quality/php-mess-detector/vendor/bin/phpmd analyze tests --ruleset quality/php-mess-detector/test-ruleset.yml --format text
```


## YAML Linter

To test all yaml files in config:

```bash
docker compose run --rm app php bin/console lint:yaml config/ --parse-tags
```
