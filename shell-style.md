## Zasady dotyczące pisania skryptów shellowych

- Wywołując w skryptach komendy preferujemy długie nazwy opcji.
    - &#128504; `coverage --missing`
    - &#65794; `coverage -m`
- Dla czytelności zawijamy długie komendy.
    - &#128504;
        ``` bash
        docker run                                     \
            --tty                                      \
            --interactive                              \
            --rm                                       \
            --name load-fixtures                       \
            my-django-app                              \
            /srv/http/my-django-app/manage.sh dumpdata \
                --indent   4                           \
                --format   json                        \
                --settings my_app.settings             \
                --no-color                             \
                my_app.Message > /tmp/dump.json
        ```
    - &#65794;
        ``` bash
        docker run --tty --interactive --rm --name load-fixtures my-django-app /srv/http/my-django-app/manage.sh dumpdata --indent 4 --format json --settings my_app.settings --no-color my_app.Message > /tmp/dump.json
        ```
