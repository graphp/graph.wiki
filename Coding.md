## Coding style guide

We're trying to stick to [PSR-2](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-2-coding-style-guide.md) as closely as possible.

So if you're planning to contribute to this project (sending in PRs), please make sure to adhere to our current coding style.

## Unit tests

To run the test suite, you need PHPUnit. Go to the project root and run:

```bash
$ phpunit
```

Test coverage is one of the areas that have seen some significant improvement during the past months. Every single one of the more recent PRs has 100% code coverage. Current coverage output is included in Travis build status.

Locally, it can also be obtained by running the following command:

```
$ phpunit --coverage-html=build/coverage
```

It's our preferred workflow to check the resulting `build/coverage/index.html` for coverage results (test driven development) and improve where necessary.
