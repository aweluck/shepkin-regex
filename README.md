# shepkin-regex

Учебный пакет ЛР6 Щепкина В.А. для ALT p11. Содержит две программы.

- `shepkin-regex-find REGEX` читает stdin и выводит совпавшие строки. Опция `--captures` выводит позиции и содержимое каждого кармана.
- `shepkin-regex-replace REGEX REPLACEMENT STRING` заменяет первое совпадение. Поддерживает ссылки на карманы, экранирование обратной косой черты, `&` и опцию `--color`.

```sh
make -C sources all
make -C sources check
make -C sources clean
gear-hsh --workdir="$HOME/.tmp/.private/shepkin-lab06-build"
```

Файл `.gear/rules` определяет архив исходников для RPM. Экспериментальная сборка `make -C sources leak` используется только для измерения памяти.

Отчёт, дополнительные эталоны и функциональная проверка находятся в [персональном репозитории](https://github.com/aweluck/altpkg-shepkin/tree/dev/lab06).
