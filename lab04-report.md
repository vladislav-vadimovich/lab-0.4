# Звіт з лабораторної роботи 4

## Реалізація бази даних для вебпроєкту

### Інформація про команду
- Назва команди: Дрізд

- Учасники:
  - Дроздов Владислав Вадимович (Менеджер)

## Завдання

### Обрана предметна область

Предметна область: інтернет-магазин з системою відгуків.
У вебзастосунку зберігаються такі дані:
Відгуки користувачів (ім’я, email, повідомлення, дата створення)
Товари магазину (назва, опис, ціна, кількість на складі, дата додавання)
Замовлення (ім’я клієнта, email, загальна сума, статус, дата створення)

### Реалізовані вимоги

Вкажіть, які рівні завдань було виконано:

- [✅] Рівень 1: Створено базу даних SQLite з таблицею для відгуків, реалізовано базові CRUD операції, створено адмін-панель для перегляду та видалення відгуків, додано функціональність магазину з таблицями для товарів та замовлень
- [ ] Рівень 2: Створено додаткову таблицю, релевантну предметній області, реалізовано роботу з новою таблицею через адмін-панель, інтегровано функціональність у застосунок
- [ ] Рівень 3: Розширено функціональність двома додатковими функціями, що суттєво покращують користувацький досвід

## Хід виконання роботи

### Підготовка середовища розробки

Python: 3.14
Бібліотеки: Flask, SQLite3 (вбудована)
Інші інструменти: VS Code, Git, GitHub Desktop
Додаткові розширення: None

### Структура проєкту

Наведіть структуру файлів та директорій вашого проєкту:

project/
├── app.py
├── models.py
├── routes/
│   ├── __init__.py
│   ├── admin.py
│   ├── feedback.py
│   └── shop.py
├── templates/
│   ├── base.html
│   ├── admin/
│   ├── feedback/
│   └── shop/
├── static/
│   ├── css/
│   ├── js/
│   └── images/
├── db.sqlite
└── lab-reports/
    └── lab04-report-student-id.md


### Проектування бази даних

#### Схема бази даних

Таблиця "feedback":
- id (INTEGER, PRIMARY KEY)
- name (TEXT, NOT NULL)
- email (TEXT, NOT NULL)
- message (TEXT, NOT NULL)
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

Таблиця "products":
- id (INTEGER, PRIMARY KEY)
- name (TEXT, NOT NULL)
- description (TEXT)
- price (REAL, NOT NULL)
- stock (INTEGER, DEFAULT 0)
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

Таблиця "orders":
- id (INTEGER, PRIMARY KEY)
- customer_name (TEXT, NOT NULL)
- customer_email (TEXT, NOT NULL)
- total_amount (REAL, NOT NULL)
- status (TEXT, DEFAULT 'pending')
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)


```
Таблиця "feedback":
- id (INTEGER, PRIMARY KEY)
- name (TEXT, NOT NULL)
- email (TEXT, NOT NULL)
- message (TEXT, NOT NULL)
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

Таблиця "products":
- id (INTEGER, PRIMARY KEY)
- name (TEXT, NOT NULL)
- description (TEXT)
- price (REAL, NOT NULL)
- stock (INTEGER, DEFAULT 0)
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

Таблиця "orders":
- id (INTEGER, PRIMARY KEY)
- customer_name (TEXT, NOT NULL)
- customer_email (TEXT, NOT NULL)
- total_amount (REAL, NOT NULL)
- status (TEXT, DEFAULT 'pending')
- created_at (TIMESTAMP, DEFAULT CURRENT_TIMESTAMP)

[Додайте інші таблиці, якщо реалізовано]
```



### Опис реалізованої функціональності

#Опис реалізованої функціональності

Система відгуків
Користувачі можуть залишати відгуки через форму на /feedback/.
Відгуки зберігаються у таблиці feedback.
В адмін-панелі /admin/ можна переглядати всі відгуки та видаляти їх.
Магазин
Каталог товарів доступний на /shop/.
Товари додаються через форму на тій же сторінці.
Відображається список товарів з назвою та ціною.
Адміністративна панель
Доступ до /admin/
Перегляд відгуків з можливістю видалення
Управління товарами (планується розширення)
Управління замовленнями (планується розширення)
Додаткова функціональність
Наразі не реалізовано, але передбачено розширення для роботи з користувачами, історією замовлень, знижками тощо.

#### Додаткова функціональність (якщо реалізовано)

Опишіть додаткові таблиці та функції, які було реалізовано для рівнів 2 та 3.

## Ключові фрагменти коду

import sqlite3

def init_db():
    conn = sqlite3.connect('db.sqlite')
    cursor = conn.cursor()
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS feedback (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            email TEXT NOT NULL,
            message TEXT NOT NULL,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS products (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            name TEXT NOT NULL,
            description TEXT,
            price REAL NOT NULL,
            stock INTEGER DEFAULT 0,
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    cursor.execute('''
        CREATE TABLE IF NOT EXISTS orders (
            id INTEGER PRIMARY KEY AUTOINCREMENT,
            customer_name TEXT NOT NULL,
            customer_email TEXT NOT NULL,
            total_amount REAL NOT NULL,
            status TEXT DEFAULT 'pending',
            created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
        )
    ''')
    conn.commit()
    conn.close()

### Ініціалізація бази даних

CRUD операціЇ
def add_feedback(name, email, message):
    conn = sqlite3.connect('db.sqlite')
    cursor = conn.cursor()
    cursor.execute(
        'INSERT INTO feedback (name, email, message) VALUES (?, ?, ?)',
        (name, email, message)
    )
    conn.commit()
    conn.close()
Читання
def get_all_feedback():
    conn = sqlite3.connect('db.sqlite')
    conn.row_factory = sqlite3.Row
    cursor = conn.cursor()
    cursor.execute('SELECT * FROM feedback ORDER BY created_at DESC')
    feedback = cursor.fetchall()
    conn.close()
    return feedback
Оновлення
def update_order_status(order_id, status):
    conn = sqlite3.connect('db.sqlite')
    cursor = conn.cursor()
    cursor.execute(
        'UPDATE orders SET status = ? WHERE id = ?',
        (status, order_id)
    )
    conn.commit()
    conn.close()
Видалення
def delete_feedback(feedback_id):
    conn = sqlite3.connect('db.sqlite')
    cursor = conn.cursor()
    cursor.execute('DELETE FROM feedback WHERE id = ?', (feedback_id,))
    conn.commit()
    conn.close()
Приклад маршруту
@app.route('/feedback', methods=['GET', 'POST'])
def feedback():
    if request.method == 'POST':
        name = request.form['name']
        email = request.form['email']
        message = request.form['message']
        add_feedback(name, email, message)
        flash('Дякуємо за ваш відгук!', 'success')
        return redirect(url_for('feedback'))
    return render_template('feedback.html', feedbacks=get_all_feedback())

### Робота зі зв'язками між таблицями

Наведіть приклад запиту з використанням JOIN для отримання пов'язаних даних:

```python
def get_order_details(order_id):
    conn = sqlite3.connect('db.sqlite')
    conn.row_factory = sqlite3.Row
    cursor = conn.cursor()
    cursor.execute('''
        SELECT o.*, oi.quantity, p.name, p.price
        FROM orders o
        JOIN order_items oi ON o.id = oi.order_id
        JOIN products p ON oi.product_id = p.id
        WHERE o.id = ?
    ''', (order_id,))
    details = cursor.fetchall()
    conn.close()
    return details
```

## Розподіл обов'язків у команді

Опишіть внесок кожного учасника команди:

- Дроздов Владислав Вадимович (вся робота)

## Скріншоти

Додайте скріншоти основних функцій вашого вебзастосунку:

### Форма зворотного зв'язку

![Форма зворотного зв'язку](https://ibb.co/KxhVN3F2)

### Каталог товарів

![Каталог товарів](https://ibb.co/1fD27cSk)

### Адміністративна панель

![Адмін-панель](https://ibb.co/Tq4NZ24V)

### Управління замовленнями

![Управління замовленнями](-)

### Додаткова функціональність

![Додаткова функція](шлях/до/скріншоту)

## Тестування

### Сценарії тестування

Додавання нового відгуку та перевірка його відображення в адмін-панелі
Створення товару та перевірка його відображення в каталозі
Видалення відгуків через адмін-панель
Перевірка заповнення полів форми
Перевірка, що сторінки /feedback/, /admin/, /shop/ відкриваються


## Висновки

Реалізовано базову функціональність системи відгуків та магазину
Набуто навички роботи з SQLite та Flask
Виникали труднощі з організацією Blueprints та шляхами до шаблонів, але вони були вирішені
Командна робота була організована за функціональними блоками
У майбутньому можна додати систему користувачів, історію замовлень, кошик та промокоди
Очікувана оцінка: [6-7 балів]

Обґрунтування: Успішно реалізовано всі завдання першого рівня, застосовано творчий підхід до організації структури проекту, всі функції працюють коректно, запізнення в часі.
