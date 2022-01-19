## Instance
### Assigning
Before instantiating a new object, you have to pick the language you want the class to translate the values to. So you would have to chose one of these:
```php
$de = new tei187\Slownie\DE(); // German
$en = new tei187\Slownie\EN(); // English
$pl = new tei187\Slownie\PL(); // Polish
```
### Constructor parameters
Each language's constructor has 4 parameters that can be assigned.
1. `value` - (string), the value to translate.
2. `currency` - (integer/string), the currency to use.
3. `exponent-as-fraction` flag - (boolean), display exponent values as words or fraction (ex. "fifty cents" or "dollar 50/100").
4. `currency-as-code` flag - (boolean), display currency as words or ISO code (ex. "United States dollars" or "USD").


## Input
### Values
Due to concerns and different methods of handling large integer or high-precision float values, the currency values have to be input as or convert to the form of string. As such, handling integer and float input values has to be done separately and is not considered to be within the scope of this package.
### Currencies
Currencies can be input as ISO 4217 string or digit code ([reference](https://github.com/tei187/Slownie/blob/a0c9869b42f2ec614f8b0ea92e953841bc90b762/src/Resources/ISO4217/Xref.php#L168)). String code method is not case-sensitive. Digit code can be input as both string or integer (lack of preceding zeroes is handled by the [Currency class check](https://github.com/tei187/Slownie/blob/a0c9869b42f2ec614f8b0ea92e953841bc90b762/src/Slownie/Currency.php#L48)).