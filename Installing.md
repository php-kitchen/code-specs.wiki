## Requirements

**`>=PHP5.6.0` is required.**

To install this library in your project run follwoing command in the terminal:

```bash
composer require dekeysoft/pu-tester
```

or download an archive from [GitHub](https://github.com/dekeysoft/pu-tester).

Once you've intalled the library you should use Tester trait in your base test case or in specific test case like in following example:
```php
class TestCase extends \PHPUnit_Framework_TestCase {
    use \DeKey\Tester\Tester;

    public function testSomeMethod() {
        $tester = $this->createTester();
        ......
    }
}
```