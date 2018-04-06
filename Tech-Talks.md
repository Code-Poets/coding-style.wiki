# TECH TALK 1 - WPROWADZENIE DO TESTÓW 
## PO CO W OGÓLE TESTY?
Mój kod działa, sprawdziłem ręcznie.

// Dyskusja


## RODZAJE TESTOW (bardzo z grubsza) 
1) **Unit testy** - u nas: praktycznie brak :(
 **MORE**: [Wprowadzenie Jeffa Knuppa](https://jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/)

2) **Component unit testy** (w Pythonie ciężko o dobry przykład)
3) **Testy kontraktowe** (contract tests), np. pact 
 **MORE**: [Pact](https://docs.pact.io/)
      [Consumer Driven Contracts](https://docs.pact.io/)

4) **Integration testy** - u nas: wiekszosc (django testy z odpaleniem DB i stawianiem lokalnie serwera)
5)  **E2E testy**- u nas: kilka testow do odpalania na klastrze (api-integration*.py)

### Piramida: ~70/20/10
Najwięcej unit testów, mniej integration testów, najmniej E2E. Testy akceptacyjne (mające na celu potwierdzenie, że w kodzie "nie ma już błędów", np. demo dla klienta) często są w formie E2E testów.

**MORE**: [Gradacja i rodzaje testów wg inżynierów Google](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)


## UNIT TESTY - CZYM SA?

FIRST properties
* **Fast** - k * 100 or k *1000 / sec
* **Isolates** - failure reason is obvious
* **Repeatable** - produce same result depsite of order, time, running alone or as a part of test suite
* **Self-validating** - no one has to decide
* **Timely** - are there early enough (ideally, before the code)

**MORE**: [FIRST - właściwości Unit Testów](http://agileinaflash.blogspot.com/2009/02/first.html)


## DEMO


## TESTY INTEGRACYJNE A UNIT TESTY - przykład
funkcja: `validate_report_computed_task_time_window` (w `concent_api/core/validation.py`) 

test: `test_core_views.test_send_should_return_http_400_if_task_to_compute_younger_than_report_computed`

Co zyskujemy pisząc preferując unit testy (nad integration testy) do testowania małych kawałków kodu (unit-ów)? 
* szybkość 
* łatwiejszy setup
* dokładność (w przypadku faila)

-----------------------------------
## HAUSAUFGABE:

Napisać test jednostkowy dla funkcji i porównać czas trwania z testem integracyjnym django (`python manage.py test core.tests.test_core_views.CoreViewSendTest.test_send_should_return_http_400_if_task_to_compute_younger_than_report_computed`):

```python
def validate_report_computed_task_time_window(report_computed_task):
    assert isinstance(report_computed_task, message.ReportComputedTask)

    if report_computed_task.timestamp < report_computed_task.task_to_compute.timestamp:
        raise Http400("ReportComputedTask timestamp is older then nested TaskToCompute.")
```
        
HINT: Można użyć `self.assertRaises()` z `unittest` albo `pytest.raises()`