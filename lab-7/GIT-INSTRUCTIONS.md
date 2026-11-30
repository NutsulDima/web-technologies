# Як завантажити лабу 7 на GitHub

## Основний репозиторій (завдання 1-3)
```bash
cd lab-7
git init
git add .
git commit -m "Lab 7: Flexbox froggy, weather layout"
git branch -M main
git remote add origin https://github.com/<ваш-логін>/<назва-репозиторію>.git
git push -u origin main
```

## Завдання 4: НОВИЙ репозиторій `landing-keepsake`
Створіть порожній репозиторій `landing-keepsake` на GitHub, потім у папці `landing-keepsake` (лежить поруч із `lab-7` в архіві) виконайте ті самі команди (змінивши URL).

## Завдання 5: GitHub Pages
Repository -> Settings -> Pages -> Source: "Deploy from a branch" -> Branch: main, папка / (root) -> Save.
Посилання буде https://<ваш-логін>.github.io/landing-keepsake/ — додайте його в README.md.
