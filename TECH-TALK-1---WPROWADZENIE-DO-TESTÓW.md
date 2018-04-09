## PO CO W OGÓLE TESTY?
"_Mój kod działa, sprawdziłem ręcznie_" - Anonimowy Programista

![źródło: https://android.jlelse.eu/basics-of-unit-testing-affdd2273310](https://cdn-images-1.medium.com/max/1600/1*mpofs4MkBpXuRZDpeXCcIA.png)

Testy zapewniają nam, m. in.:
* powtarzalność wyników (podczas ręcznego wykonywania testu, człowiek może łatwo popełnić błąd)
* oszczędność czasu - raz napisane testy będą służyć wciąż i wciąż
* dobrze napisane testy mogą być doskonałą dokumentacją dla kodu, która zawsze będzie aktualna (jeśli nie - testy nie będą przechodzić)

// Dyskusja


## RODZAJE TESTÓW (bardzo z grubsza) 
1) **Testy jednostkowe** (ang. _unit tests_) - u nas: praktycznie brak :(
 **WIĘCEJ**: [Wprowadzenie Jeffa Knuppa](https://jeffknupp.com/blog/2013/12/09/improve-your-python-understanding-unit-testing/)

2) **Testy komponentowe** (ang. _component unit tests_)(w Pythonie ciężko o dobry przykład)
3) **Testy kontraktowe** (ang. _contract tests_), np. pact 
 **WIĘCEJ**: [Pact](https://docs.pact.io/), 
      [Consumer Driven Contracts](https://martinfowler.com/articles/consumerDrivenContracts.html)

4) **Testy integracyjne** (ang. _integration tests_) - u nas: wiekszość (django testy z odpaleniem DB i stawianiem lokalnie serwera)
5)  **Testy systemowe**- (ang. _End To End Test_ lub _E2E tests_) u nas: kilka testow do odpalania na klastrze (api-integration*.py)

### Piramida: ~70/20/10
Podstawą piramidy powinny być testy jednostkowe - ze względu na szybkość, precyzję, łatwość przygotowania/napisania. Następne powinny być testy integracyjne, które sprawdzą kooperację pomiędzy komponentami, np. przepływ (ang. _flow_) lub zgodność interfejsów.
Na samym szczycie powinny być testy E2E. Są one "najcięższe" i najbardziej kosztowne w napisaniu/utrzymaniu. Można ich używać jako testów akceptacyjnych (testów mających na celu potwierdzenie, że w kodzie "nie ma już błędów", np. demo dla klienta).

**WIĘCEJ**: [Gradacja i rodzaje testów wg inżynierów Google](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html)


## TESTY JEDNOSTKOWE - CZYM SĄ?

Powinny mieć właściwości _FIRST_ 
* **Fast** - szybkie: kilkaset / kilka tysięcy testów na sekundę
* **Isolates** - izolacja: przyczyna nieprzechodzenia testu jest oczywista
* **Repeatable** - powtarzalność:  dają ten sam rezultat, niezależnie od kolejności, czasu (pory), faktu puszczania w izolacji bądź w zestawie (tzw. _test suit_ - "garnitur", zestaw, klasa testów)
* **Self-validating** - samosprawdzające: nie potrzeba eksperta z domeną wiedzą, żeby określić czy test przeszedł czy nie; dają jednoznaczną odpowiedź - _tak/nie_
* **Timely** - o czasie: są dostępne (mogą być użyte do sprawdzenia kodu) wystarczająco wcześnie (w idealnym świecie - przed powstaniem kodu produkcyjnego)

**WIĘCEJ**: [FIRST - właściwości testów jednostkowych](http://agileinaflash.blogspot.com/2009/02/first.html)


## DEMO


## TESTY INTEGRACYJNE A TESTY JEDNOSTKOWE - przykład
funkcja: `validate_report_computed_task_time_window` (w `concent_api/core/validation.py`) 

test: `test_core_views.test_send_should_return_http_400_if_task_to_compute_younger_than_report_computed`

Co zyskujemy preferując testy jednostkowe (nad testy integracyjne) do testowania małych kawałków kodu (unit-ów)? 
* szybkość 
* łatwiejszy przygotowanie (_setup_)
* dokładność (w przypadku nieprzechodzia testu łatwiej zidentyfikować przyczynę - błąd w kodzie)


## WNIOSKI
Piszmy test jednostkowe! :)

![źródło: https://ardalis.com](https://ardalis.com/wp-content/files/media/image/Windows-Live-Writer/b42b44dd7c37_12B1D/image_10.png)

-----------------------------------
## ZADANIE "DOMOWE":

Napisać test jednostkowy dla funkcji i porównać czas trwania z testem integracyjnym django (`python manage.py test core.tests.test_core_views.CoreViewSendTest.test_send_should_return_http_400_if_task_to_compute_younger_than_report_computed`):

```python
def validate_report_computed_task_time_window(report_computed_task):
    assert isinstance(report_computed_task, message.ReportComputedTask)

    if report_computed_task.timestamp < report_computed_task.task_to_compute.timestamp:
        raise Http400("ReportComputedTask timestamp is older then nested TaskToCompute.")
```
        
**PODPOWIEDŹ**: Można użyć `self.assertRaises()` z `unittest` albo `pytest.raises()`