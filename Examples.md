# Value expectations
```php
public function testValueOf() {
        $tester = $this->createTester();
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->valueOf(10)
            ->isNotEmpty()
            ->isNotNull()
            ->isTheSameAs(10)
            ->isNotTheSameAs(15);
}
```

# Boolean expectations
```php
public function testBoolean() {
        $tester = $this->createTester();
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->boolean(true)
            ->isNotEmpty()
            ->isNotNull()
            ->isNotTheSameAs(false)
            ->isTrue();
}
```

# String expectations
```php
public function testBoolean() {
        $tester = $this->createTester();
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->string('abcdefg')
            ->isNotEmpty()
            ->isNotNull()
            ->isNotTheSameAs('abcdefg')
            ->contains('a')
            ->doesNotContain('x')
            ->startsWith('a')
            ->endsWith('g');
}
```

# Exception expectations
```php
public function testException() {
        $tester = $this->createTester();
        $exception = new \Exception('Test message', 123);
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->exception($exception)
            ->hasMessage('Test message')
            ->hasCode(123);
}
```

# Class expectations
```php
public function testTheClass() {
        $tester = $this->createTester();
        $thisClass = get_class($this);
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->theClass($thisClass)
            ->isExist();
}
```

# Array expectations
```php
public function testTheArray() {
        $tester = $this->createTester();
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->theArray([])
            ->isEmpty();
}
```

# Object expectations
```php
public function testObject() {
        $tester = $this->createTester();
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->object($this)
            ->isNotEmpty();
}
```

# File expectations
```php
public function testFile() {
        $tester = $this->createTester();
        $tester->checksScenario('Example of basic usage')
            ->expectsThat('everything works')
            ->file(__FILE__)
            ->isExist()
            ->isEqualTo(__FILE__);
}
```