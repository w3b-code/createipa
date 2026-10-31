# createipa

Сборка неподписанного IPA приложения Anixart для iPhone одной кнопкой.

**Запуск:** Actions → «Build Anixart IPA» → Run workflow.

Код берётся из приватного основного репозитория. Готовый IPA загружается в его Releases, тег `v<версия>`. В этом репозитории нет кода приложения; вывод сборки в логи не печатается.

**Настройка (один раз):** добавьте секрет `ANIXART_TOKEN` в Settings → Secrets and variables → Actions. Это fine-grained token с доступом только к основному репозиторию и правом Contents: Read and write.
