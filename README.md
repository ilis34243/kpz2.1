# simple-project

Навчальна TypeScript-бібліотека, на прикладі якої показано роботу з `package.json`, залежностями, змінними оточення, семантичним версіонуванням та базовими конструкціями TypeScript (типи, інтерфейси, класи, generics).

Проєкт еволюціонує від версії 0.1.0 до 2.0.0, кожен крок зафіксовано окремим комітом і git-тегом. Якість коду контролюють ESLint, Prettier, Husky та Commitlint.

## Запуск

```bash
npm i
npm run demo
npm run build
```

Перевірки перед комітом:

```bash
npm run typecheck
npm run lint
npm run format:check
```

## Еволюція версій

| Версія | Що додано                                                         | Тип зміни |
| ------ | ----------------------------------------------------------------- | --------- |
| 0.1.0  | Прості функції `add`, `capitalize` з типом `any`                  | MINOR     |
| 0.2.0  | Ті самі функції з типами `number` і `string`                      | MINOR     |
| 0.3.0  | `formatNumber` та складний тип `NumberFormatOptions`              | MINOR     |
| 0.4.0  | Інтерфейс `User` та generic-функція `groupBy<T>`                  | MINOR     |
| 0.5.0  | Клас `Logger`, змінні оточення через `.env` і `zod`               | MINOR     |
| 1.0.0  | Стабілізація API, заборона `any`, поля `exports` у `package.json` | MAJOR     |
| 2.0.0  | Breaking change: `add` приймає `number[]`                         | MAJOR     |

Теги релізів: `v0.1.0`, `v0.2.0`, `v0.3.0`, `v0.4.0`, `v0.5.0`, `v1.0.0`, `v2.0.0`.

## Приклади використання

```ts
import { add, capitalize, formatNumber, groupBy, Logger, type User } from 'simple-project';

add([2, 3, 4]);
capitalize('hello');
formatNumber(123.456, { precision: 2 });

const users: User[] = [
  { id: 1, name: 'Alice' },
  { id: 2, name: 'Bob' },
];
groupBy(users, 'name');

const logger = new Logger('debug');
logger.info('Application started');
logger.debug('Extra debug info');
```

## Змінні оточення

Файл `.env` лежить у корені проєкту та не потрапляє в репозиторій.

| Ключ            | Значення                                                             | За замовчуванням |
| --------------- | -------------------------------------------------------------------- | ---------------- |
| `APP_PRECISION` | ціле число від 0 до 10, кількість знаків після коми у `formatNumber` | 2                |
| `LOG_LEVEL`     | `silent`, `info` або `debug`                                         | info             |

Приклад:

```env
APP_PRECISION=3
LOG_LEVEL=debug
```

## Husky

- `pre-commit` запускає `npm run lint && npm run format:check && npm run typecheck`.
- `commit-msg` перевіряє повідомлення за стандартом Conventional Commits.
- Файл `.npmrc` задає повідомлення для `npm version` у форматі `chore(release): %s`, щоб `commit-msg` пропускав релізні коміти.
