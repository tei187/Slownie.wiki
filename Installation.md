## Composer
1. Download and install [Composer](https://getcomposer.org/download/).
2. In your main repository director use:
  ```powershell 
  composer require tei187/slownie 
  ```

## Manual
1. Download package.
2. Extract **"src"** directory and put its' contents in preferred target path.
3. **require the `loader.php`** file in your script, like this:
```php
require_once( PATH_TO_EXTRACTED_SRC . "/loader.php" );
```
