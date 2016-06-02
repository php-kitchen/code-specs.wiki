Using Tester you build your expectation by chaining method calls of a tester. All of the expectations have following format:
```php
$tester = $this->createTester();
$tester->{checksSpecification|checksScope - optional}->{expectsThat|expectsTo - required}->{type of a variable}->{expectations of a variable}
```

Explanation for the format parts:
* checksSpecification|checksScope - optional method that defines scenario tester checks. If test fails scenario would be concatenated to the test name and console output will contain following line "{test name} | {specified scenario}"
* expectsThat|expectsTo - defines the expectations of a tester. If a test fails this message will be put to console output. You can leave message empty.
* type of a variable - defines a type of variable being examined. Following types are available:
  * valueOf - means no type is specified. Starts a chain of basic "value" expectations.
  * boolean - starts a chain of expectations available for "boolean" type. Also includes all of the "value" expectations. 
  * string - starts a chain of expectations available for "string" type. Also includes all of the "value" expectations.
  * theArray - starts a chain of expectations available for "array" type. Also includes all of the "value" expectations. 
  * object - starts a chain of expectations available for any objects. Also includes all of the "value" expectations. 
  * exception - starts a chain of expectations available for thrown exceptions. Also includes all of the "object" expectations. 
  * theClass - starts a chain of expectations available for classes. Does not include any of the expectations previously mentioned.
  * file - starts a chain of expectations available for a filesystem files. Does not include any of the expectations previously mentioned.