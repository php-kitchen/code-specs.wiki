Using Tester you build your expectation by chaining method calls of a tester. All of the expectations have following format:
```php
$tester = $this->createTester();
$tester->{checksSpecification|checksScope - optional}->{expectsThat|expectsTo - required}->{type of a variable}->{expectations of a variable}
```

Exapanation for the format parts:
* checksSpecification|checksScope - optional method that defines scenario tester checks. If test fails scenario would be concatinated to the test name and console output will contain following line "{test name} | {specified scenario}"
* expectsThat|expectsTo - defines the expectaion of a tester. If test fails this message will be put to console output. You can leave message empty.
* type of a variable - defines a type of variable being examinated. Following types are available:
  * valueOf - means no type is specified. Starts a chain of basic "value" expectations.
  * boolean - starts chain of expectations available for "boolean" type. Also includes all of the "value" expectations. 