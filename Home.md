Goal of this library is to introduce "Tester" role to PHPUnit tests. Tester is responsible for verification of correct results so any asserts being made by tester and not by test. To achive the goal of a readable tests all of the assertions being build by tester as as chained method calls with a readable self explained method names. Example:

```php
public function testCalculateIncome() {
        $tester = $this->createTester();
        $service = new IncomeService();
        $tester->checksScenario('Service calculates income to the system.')
            ->expectsThat('calculated income matches expected income.')
            ->valueOf($service->calculateIncome())
            ->isEqualTo(self::EXPECTED_INCOME);
}
```
PHPUnit Tester also decorates errors output so, for example, if "IncomeService" service from example above will incorrectly calculate income the eror output will include follwoing message: "Tester expects that calculated income matches expected income." and scenario would be concatinated to the test name and output as "testCalculateIncome | Service calculates income to the system."

Wiki contains following paragraphs:
* [[Installing|Installing]]
* [[Usage|Usage]]
* [[Examples|Examples]]