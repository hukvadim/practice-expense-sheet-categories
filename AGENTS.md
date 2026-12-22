# AGENTS.md — Таблиця витрат для ФОП: куди пішли гроші цього місяця

Завдання DevGuide: https://devguide.com.ua/practice/expense-sheet-categories · starter v1.0.0 · категорія: automation

1. Спільні правила DevGuide (робота, перевірка, паспорт рішення, прев'ю, здача) — прочитай на початку,
   перед перевіркою і перед здачею:
   https://raw.githubusercontent.com/hukvadim/devguide-practice-standard/main/v1/AGENTS.md
   Якщо адреса недоступна: веди PROGRESS.md, наприкінці створи devguide/solution.json і
   devguide/media/preview.webp (справжній скриншот), не записуй секретів і приватних даних.
2. Вимоги цього завдання — README.md.
3. Перевірки для `checks` у devguide/solution.json (id → що перевірити):

- validation: Дата, категорія і додатна сума обов’язкові.
- month-filter: Місячне зведення враховує лише вибраний місяць.
- chart: Діаграма показує категорії без нульових значень.
- limits: Ліміт підсвічується лише при перевищенні.
- reconcile: Сума всіх категорій дорівнює сумі витрат того самого місяця.

Паспорт: `task.slug` = `expense-sheet-categories`, `task.version` = `1.0.0`.
