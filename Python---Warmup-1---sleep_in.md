#Python > Warmup-1 > sleep_in 

Result: Incorrect
Error message: Error:sleep_in() takes exactly 2 arguments (0 given)
Reference: [CodingBat Python Example Code](http://codingbat.com/doc/python-example-code.html)

`global weekday, vacation`

`def isWeekday():`
  `weekday = True`
  `return weekday`

`def isVacation():`
  `vacation = True`
  `return vacation`

`def sleep_in(weekday, vacation):`
  `if sleep_in(False, False): return True`
  `if sleep_in(True, False): return False`
  `if sleep_in(False, True): return True`

`def main():`
  `isWeekday()`
  `isVacation()`
  `sleep_in()`

`main()`