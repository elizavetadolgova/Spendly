# Spendly — трекер личных расходов и бюджета

**Индивидуальная работа № 1 · Вариант 2 (Управление личными расходами)**  
**Учебное заведение:** Centrul de Excelență în Informatică și Tehnologii Informaționale (CEITI)  
**Студент:** Долгова Елизавета (Dolgova Elizaveta) · **Группа:** P-2524R  
**Преподаватель:** Gairunova Natalia · **Год:** 2026  

`Статус: Планирование завершено` · `Платформы: Windows / macOS / Android / iOS` · `UML: PlantUML` · `UI/UX: Figma`

---

## О проекте

**Spendly** — кроссплатформенный трекер личных финансов с функцией **«Умный дневной лимит и цели-копилки»**. Приложение помогает вести учёт доходов и расходов по категориям («Еда», «Транспорт», «Дом», «Развлечения»), автоматически рассчитывает безопасную сумму трат на текущий день из остатка месячного бюджета, отслеживает прогресс накоплений и формирует наглядные месячные отчёты с выгрузкой в PDF и CSV.

Репозиторий содержит полный комплект документации этапа планирования: пояснительную записку со спецификацией SRS и тест-сценариями, исходный код и изображения диаграмм UML, векторный макет и скриншоты интерактивного прототипа в Figma.

---

## Состав материалов репозитория

| Раздел | Файл / ресурс | Назначение |
|---|---|---|
| Итоговый отчёт и SRS | [Spendly_Specification.docx](project_docs/Spendly_Specification.docx) | Пояснительная записка (CEITI), SRS (`FR-01–FR-16`, `NFR-01–NFR-06`), 22 тест-сценария, матрица трассируемости |
| Диаграмма Use Case | [Изображение](diagrams_src/usecase_expenses.png) / [PlantUML](diagrams_src/usecase_expenses.puml) | Варианты использования приложения Spendly |
| Диаграмма Activity | [Изображение](diagrams_src/activity_monthly_report.png) / [PlantUML](diagrams_src/activity_monthly_report.puml) | Алгоритм генерации и экспорта месячного отчёта |
| Макет и экраны UI | [spendly_prototype.svg](ui_kit_figma/spendly_prototype.svg) / [Обзор экранов](ui_kit_figma/spendly_screens_overview.png) / [Каталог экранов](ui_kit_figma/frames/) | Векторный прототип и 10 экранов (840x540 px) |
| Интерактивный Figma | [Открыть макет (Design)](https://www.figma.com/design/Ky30SAv1rHPhtO41CxoY7x) / [Запустить прототип (Play)](https://www.figma.com/proto/Ky30SAv1rHPhtO41CxoY7x/Spendly?node-id=1-2&starting-point-node-id=1-2&scaling=min-zoom&show-proto-sidebar=1) | Интерактивные переходы, Smart Animate и сквозные сценарии |

---

## Логические модули и возможности прототипа

* **M1. Учёт транзакций:** добавление, редактирование и удаление доходов/расходов с привязкой к дате и категории (`FR-01–FR-04`).
* **M2. Категории, фильтрация и поиск:** фильтрация по категориям («Все», «Еда», «Транспорт», «Дом», «Развлечения») и мгновенный поиск со сбросом (`FR-05–FR-06`).
* **M3. Умный дневной лимит:** настройка месячного бюджета, автоматический расчёт безопасного лимита на день и предупреждение при приближении к порогу (`FR-07–FR-09`).
* **M4. Цели-копилки:** создание финансовых целей и пополнение накоплений с индикацией прогресса (`FR-10–FR-11`).
* **M5. Месячные отчёты и экспорт:** проверка наличия данных за период, сравнение плана и факта, графики по категориям и экспорт в PDF / CSV (`FR-12–FR-14`).
* **M6. Кроссплатформенная синхронизация:** автономная работа при отсутствии сети и синхронизация данных между Windows, macOS, Android и iOS (`FR-15–FR-16`, `NFR-01`).

---

## Обзор экранов интерактивного прототипа

![Обзор экранов прототипа Spendly](ui_kit_figma/spendly_screens_overview.png)

---

## Команды Git для публикации репозитория

```bash
git clone https://github.com/elizavetadolgova/Spendly.git
# или инициализация из локальной папки проекта:
cd Spendly
git init
git config user.name "Dolgova Elizaveta"
git config user.email "elizavetadolgova347@gmail.com"
git status

git add README.md .gitignore
git commit -m "Первый коммит: структура проекта Spendly и файл README"

git add diagrams_src/
git commit -m "Добавлены UML-диаграммы Use Case и Activity с исходниками PlantUML"

git add ui_kit_figma/
git commit -m "Добавлен интерактивный прототип Spendly (SVG и 10 экранов из Figma)"

git add project_docs/
git commit -m "Добавлен итоговый отчёт со спецификацией SRS и ссылками на проект"

git branch -M main
git remote add origin https://github.com/elizavetadolgova/Spendly.git
git push -u origin main
```
