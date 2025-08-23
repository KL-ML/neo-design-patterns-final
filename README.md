# Домашка - Фінальний проєкт

# «Генератор резюме з JSON‑опису»

## Опис завдання

У цьому фінальному домашньому завданні необхідно реалізувати генератор резюме, який демонструє застосування п'яти патернів проектування: Facade, Template Method, Factory Method, Composite, Decorator.

Завдання має на меті навчити вас:

- Правильно застосовувати патерни проектування в практичних сценаріях
- Створювати модульну, розширювану архітектуру
- Структурувати код з використанням патернів

Необхідно сформувати самодостатню HTML‑сторінку‑резюме, яка будується з єдиного джерела даних — файл `resume.json`. Усі стилі фіксовані у `styles.css`, сторонніх бібліотек або фреймворків не використовуємо. Після компіляції `main.ts` і відкриття `index.html` сторінка повинна безпомилково відобразити повне резюме, а проєкти з прапорцем `"isRecent": true` — підсвітити червоним.

## Структура проекту

```
/
├── index.html                  # Статичний макет сторінки
├── resume.json                 # Джерело даних для сторінки
├── vite.config.js              # Конфігурація Vite
├── tsconfig.json               # Конфігурація TypeScript
├── dist/                       # Директорія для збірки
└── src/
    ├── styles.css              # Базові стилі + .highlight
    ├── facade/
    │   └── ResumePage.ts       # Фасад проєкту
    ├── importer/
    │   ├── AbstractImporter.ts # Базовий Template Method
    │   └── ResumeImporter.ts   # Конкретна реалізація
    ├── blocks/                 # Конкретні блоки резюме
    │   ├── BlockFactory.ts     # Factory Method
    │   ├── HeaderBlock.ts
    │   ├── SummaryBlock.ts
    │   ├── ExperienceBlock.ts  # Composite‑контейнер
    │   ├── ProjectBlock.ts
    │   ├── EducationBlock.ts
    │   └── SkillsBlock.ts
    ├── decorators/
    │   └── HighlightDecorator.ts
    ├── models/
    │   └── ResumeModel.ts      # Типи внутрішньої моделі
    └── main.ts                 # Точка входу
```

## Запуск проекту

1. Встановлення залежностей:

   ```bash
   npm install
   ```

2. Режим розробки:

   ```bash
   npm run dev
   ```

3. Збірка для продакшену:

   ```bash
   npm run build
   ```

4. Попередній перегляд збірки:
   ```bash
   npm run preview
   ```

## Технології

- TypeScript
- Vite (збірка та розробка)
- Патерни проектування
- JSON для зберігання даних
- CSS для стилізації

# Пояснення реалізації патернів

| Патерн              | Файл/Клас                        | Опис реалізації                                                                 |
|---------------------|----------------------------------|----------------------------------------------------------------------------------|
| **Facade**          | `ResumePage.ts`                  | Метод `init()` приховує складність завантаження, обробки та рендерингу          |
| **Template Method** | `AbstractImporter.ts`, `ResumeImporter.ts` | Базовий алгоритм: `validate()` → `map()` → `render()`                  |
| **Factory Method**  | `BlockFactory.ts`                | Метод `createBlock(type, model)` створює відповідний блок                       |
| **Composite**       | `ExperienceBlock.ts` + `ProjectBlock.ts` | Один досвід містить кілька проєктів, які рендеряться рекурсивно         |
| **Decorator**       | `HighlightDecorator.ts`          | Підсвічує проєкти з `isRecent: true`, додаючи CSS-клас `.highlight`            |

---

## ➕ Як додати новий блок (наприклад, `Certificates`)

1. **Створи новий блок** `CertificatesBlock.ts` у `src/blocks`:

   ```
   import { IBlock } from './BlockFactory';

   export class CertificatesBlock implements IBlock {
     constructor(private data: any[]) {}

     render(): HTMLElement {
       const section = document.createElement('section');
       section.innerHTML = `<h2>Certificates</h2>`;
       this.data.forEach(cert => {
         const div = document.createElement('div');
         div.textContent = `${cert.title} — ${cert.issuer} (${cert.year})`;
         section.appendChild(div);
       });
       return section;
     }
   }
   ```
2. **Онови тип `BlockType` у `BlockFactory.ts`:**

   ```
   export type BlockType = 'header' | 'summary' | 'experience' | 'education' | 'skills' | 'certificates';
   ```

3. **Імпортуй та додай у `createBlock()`:**

   ```
   case 'certificates':
     return new CertificatesBlock(model.certificates);
   ```

4. **Онови `resume.json`:**

   ```
   "certificates": [
     {
       "title": "Advanced React",
       "issuer": "Meta",
       "year": "2023"
     }
   ]
   ```
5. **Онови `ResumeModel.ts`:**

   ```
   export interface ResumeModel {
     ...
     certificates?: any[];
   }
   ```

6. **Додай тип `'certificates'` у масив `blockTypes` у `ResumeImporter.render()`**

---
