## AlgoDocs API PHP Client

This client API provides all required PHP bindings for communicating with [AlgoDocs REST API](https://api.algodocs.com).

## Documentation

Please visit [AlgoDocs API Documentation](https://api.algodocs.com/) for a detailed documentation of all API methods with their parameters and expected responses.

## Installation

This library requires guzzle 7 (PHP 7.2.5 or newer) or guzzle 8 (PHP 7.4 or newer).

**Using Composer**:

```sh
composer require algodocs/algodocs-php
```
or in `composer.json`:

```json
{
    "require": {
        "algodocs/algodocs-php": "1.*"
    }
}
```

## Usage

Please, refer to the ```tests.php``` file in this repository that contains implementation of all endpoint calls such as authentication, retrieving extractors, retrieving folders, importing documents using different methods and retrieving extracted data of a single and multiple documents.

## Contributing

Bug reports and pull requests are welcome on [GitHub](https://github.com/algodocs/algodocs-php).

## License

The library is available as open source under the terms of the [MIT License](http://opensource.org/licenses/MIT).

### The MIT License (MIT)

_Copyright (c) 2022 Algosoft Ltd._

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.

## Changelog

* 10/06/2022 Initial release