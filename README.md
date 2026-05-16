# Домашнє завдання №4

## Породжувальні патерни: Singleton, Builder, Prototype

## Опис

У цьому проєкті реалізовано три породжувальні патерни проєктування на TypeScript:

- Singleton (Одинак)
- Builder (Будівельник)
- Prototype (Прототип)

Кожен патерн реалізовано в окремій директорії з прикладом використання у `main.ts`.

---

## Структура проєкту

```txt
src/
├── singleton/
│   ├── AppConfigService.ts
│   └── main.ts
│
├── builder/
│   ├── DocumentBuilder.ts
│   └── main.ts
│
├── prototype/
│   ├── UserProfilePrototype.ts
│   ├── UserProfile.ts
│   └── main.ts
```

---

## Використані патерни

### Singleton

Забезпечує існування лише одного екземпляра сервісу конфігурації.

### Builder

Дозволяє покроково створювати текстовий документ через fluent interface.

### Prototype

Дозволяє створювати копії об’єктів через метод clone().

---

## Встановлення

```bash
npm install
```

---

## Запуск Singleton

```bash
npx ts-node src/singleton/main.ts
```

---

## Запуск Builder

```bash
npx ts-node src/builder/main.ts
```

---

## Запуск Prototype

```bash
npx ts-node src/prototype/main.ts
```
