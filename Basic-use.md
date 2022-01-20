## Instance
### Assigning
Before instantiating a new object, you have to pick the language you want the class to translate the values to. So you would have to chose one of these:
```php
$slownie = new tei187\Slownie\DE(); // German
// or
$slownie = new tei187\Slownie\EN(); // English
// or
$slownie = new tei187\Slownie\PL(); // Polish
```
If you require multiple translations in the same process, refer to [`translateTo()`](https://tei187.github.io/Slownie/classes/tei187-Slownie-Slownie.html#method_translateTo) method.
### Constructor parameters
Each language's constructor has 4 parameters that can be assigned.
1. `value` - (string), the value to translate.
2. `currency` - (integer/string), the currency to use.
3. `exponent-as-fraction` flag - (boolean), display exponent values as words or fraction (ex. "fifty cents" or "dollar 50/100").
4. `currency-as-code` flag - (boolean), display currency as fully-translated words or ISO code (ex. "United States dollars" or "USD").


## Input
### Currencies
Currencies can be input as ISO 4217 string or digit code ([reference](https://github.com/tei187/Slownie/blob/a0c9869b42f2ec614f8b0ea92e953841bc90b762/src/Resources/ISO4217/Xref.php#L168)). String code method is not case-sensitive. Digit code can be input as both string or integer (lack of preceding zeroes is handled by the [Currency class check](https://github.com/tei187/Slownie/blob/a0c9869b42f2ec614f8b0ea92e953841bc90b762/src/Slownie/Currency.php#L48)).

## Setters
### Value
Due to concerns and different methods of handling large integer or high-precision float values, the currency values have to be passed as or converted to the form of string. As such, handling integer and float input values has to be done separately and is not considered to be within the scope of this package.
To set the value for translation:
```php
$slownie->setValue("1234.56");
```
### Currency
Currency can be passed as ISO 4217 string or digit code ([reference](https://github.com/tei187/Slownie/blob/a0c9869b42f2ec614f8b0ea92e953841bc90b762/src/Resources/ISO4217/Xref.php#L168)). String code method is not case-sensitive. Digit code can be input as both string or integer (lack of preceding zeroes is handled by the [Currency class check](https://github.com/tei187/Slownie/blob/a0c9869b42f2ec614f8b0ea92e953841bc90b762/src/Slownie/Currency.php#L48)).
```php
$slownie->setCurrency("usd");
// or
$slownie->setCurrency("840");
```
You can also define a Currency class object and pass it as argument value.
```php
$currency = new \tei187\Slownie\Currency("usd");
$slownie->setCurrency($currency);
```

### Formatting
For input strings that are not seemingly well-formed floats, it may be necessary to set formatting information, using ['setFormatting()'](https://tei187.github.io/Slownie/classes/tei187-Slownie-Slownie.html#method_setFormatting) method. It accepts two parameters, first being a separator for thousands, second for decimals. After applying, the translator reparses input value.
```php
$slownie->setValue("1.234,50");
$slownie->setFormatting(".", ","); // 1234.50
```
### Flags
* #### fractions use
If you want the minor values to be returned in fractional form rather than string, use the [`setFractions()`](https://tei187.github.io/Slownie/classes/tei187-Slownie-Slownie.html#method_setFractions) method.
```php
$slownie->setValue("1234.55")->setCurrency("usd")->setFractions(true);
$slownie->output();
// will return "one thousand two hundred thirty four United States dollars 55/100"
```
* #### picker use
If you do not want to translated the currency names itself, use the [`setPickerUse()`](https://tei187.github.io/Slownie/classes/tei187-Slownie-Slownie.html#method_setPickerUse) method.
```php
$slownie->setValue("1234.55")->setCurrency("usd")->setPickerUse(true);
$slownie->output();
// will return "one thousand two hundred thirty four USD, fifty five cents"
```