# Лабораторная работа №2

## Тема: Структуры

## Задача 1: создать структуру с указателем на функцию

### Постановка задачи:

Создайте структуру, одно из полей которой является указателем на функцию. Вызовите эту функцию через имя переменной структуры и поле указателя на функцию.

### Математическая модель:

Функция сложения двух целых чисел: f(a, b) = a + b. 

### Список идентификаторов:

| Имя переменной | Тип данных | Описание |
|----------------|------------|----------|
| calc | struct Calc | Переменная структуры |
| operation | int (*)(int, int) | Указатель на функцию |
| a, b | int | Слагаемые |

### Код программы:

```c
#include <stdio.h>

int add(int a, int b)
{
    return a + b;
}

struct Calc
{
    int (*operation)(int, int);
};

int main()
{
    struct Calc calc;
    calc.operation = add;

    int a, b;
    printf("Введите два целых числа: ");
    scanf("%d %d", &a, &b);

    printf("%d + %d = %d\n", a, b, calc.operation(a, b));

    return 0;
}
```

### Результаты работы программы:

![alt text](image-28.png)


## Задача 2: структура для вектора в трёхмерном пространстве

### Постановка задачи:

Реализуйте структуру для вектора в 3D пространстве и добавьте следующие функции:

• Скалярное умножение векторов;

• Векторное произведение;

• Модуль вектора;

• Распечатка вектора.

В структуре также должно быть поле для хранения имени вектора.

### Математическая модель

Даны векторы:
![alt text](image-19.png)

Скалярное произведение:
![](image-20.png)

Векторное произведение:
![alt text](image-21.png)

Модуль вектора:
![alt text](image-22.png)

### Список идентификаторов:

| Имя переменной | Тип данных | Описание |
|----------------|------------|----------|
| name | char[20] | Имя вектора |
| x, y, z | double | Координаты вектора |
| a, b | struct Vector | Векторы |
| c | struct Vector | Результат векторного произведения |

### Код программы:

```c
#include <stdio.h>
#include <math.h>

struct Vector
{
    char name[20];
    double x, y, z;
};

double dot(struct Vector a, struct Vector b)
{
    return a.x * b.x + a.y * b.y + a.z * b.z;
}

struct Vector cross(struct Vector a, struct Vector b)
{
    struct Vector c = {"c", 0, 0, 0};
    c.x = a.y * b.z - a.z * b.y;
    c.y = a.z * b.x - a.x * b.z;
    c.z = a.x * b.y - a.y * b.x;
    return c;
}

double length(struct Vector a)
{
    return sqrt(dot(a, a));
}

void print_vector(struct Vector a)
{
    printf("%s = (%.2f, %.2f, %.2f)\n", a.name, a.x, a.y, a.z);
}

int main()
{
    struct Vector a, b;

    printf("Введите имя и координаты первого вектора: ");
    scanf("%19s %lf %lf %lf", a.name, &a.x, &a.y, &a.z);
    printf("Введите имя и координаты второго вектора: ");
    scanf("%19s %lf %lf %lf", b.name, &b.x, &b.y, &b.z);

    print_vector(a);
    print_vector(b);
    printf("Скалярное произведение: %.2f\n", dot(a, b));
    printf("Векторное произведение: ");
    print_vector(cross(a, b));
    printf("Модуль вектора %s: %.2f\n", a.name, length(a));
    printf("Модуль вектора %s: %.2f\n", b.name, length(b));

    return 0;
}
```


### Результаты работы программы:

![alt text](image-27.png)

## Задача 3: вычисление комплексной экспоненты

### Постановка задачи:

Используя структуру для представления комплексного числа, вычислите комплексную экспоненту e^z для числа z принадлежащее множеству всех комплексных чисел.

Формула экспоненты:
![alt text](image-18.png)

### Математическая модель
Экспонента вычисляется как сумма членов ряда до номера n, который вводится с клавиатуры:
![alt text](image-18.png)

Каждый следующий член получается из предыдущего умножением на z и делением на n, поэтому степени и факториалы отдельно не вычисляются.

### Список идентификаторов:

| Имя переменной | Тип данных | Описание |
|----------------|------------|----------|
| re, im | double | Действительная и мнимая части |
| z | struct Complex | Аргумент экспоненты |
| term | struct Complex | Текущий член ряда |
| sum | struct Complex | Сумма ряда |
| a, b | struct Complex | Параметры функций add и mul |
| c | struct Complex | Результат функций add и mul |
| n | int | Номер члена ряда |
| count | int | Номер последнего члена ряда, вводится с клавиатуры |

### Код программы:

```c
#include <stdio.h>

struct Complex
{
    double re;
    double im;
};

struct Complex add(struct Complex a, struct Complex b)
{
    struct Complex c = {a.re + b.re, a.im + b.im};
    return c;
}

struct Complex mul(struct Complex a, struct Complex b)
{
    struct Complex c = {a.re * b.re - a.im * b.im, a.re * b.im + b.re * a.im};
    return c;
}

int main()
{
    struct Complex z;
    struct Complex term = {1, 0};
    struct Complex sum = {1, 0};

    int count;

    printf("Введите действительную и мнимую части z: ");
    scanf("%lf %lf", &z.re, &z.im);
    printf("Введите количество членов ряда: ");
    scanf("%d", &count);

    for (int n = 1; n <= count; n++)
    {
        term = mul(term, z);
        term.re /= n;
        term.im /= n;
        sum = add(sum, term);
    }

    printf("exp(z) = %f + (%f)i\n", sum.re, sum.im);

    return 0;
}
```

### Результаты работы программы:

![alt text](image-26.png)


## Задача 4: Структура с битовыми полями для даты

### Постановка задачи:

Используя битовые поля в структуре C, создайте структуру для хранения даты (например, даты рождения).

### Математическая модель:

Для каждой части даты выделяется минимально достаточное число бит: день — 5 бит, месяц — 4 бита, год — 12 бит.

### Список идентификаторов:

| Имя переменной | Тип данных | Описание |
|----------------|------------|----------|
| day | unsigned int : 5 | День |
| month | unsigned int : 4 | Месяц |
| year | unsigned int : 12 | Год |
| birthday | struct Date | Дата рождения |
| d, m, y | int | Введённые день, месяц, год |

### Код программы:

```c
#include <stdio.h>

struct Date
{
    unsigned int day : 5;
    unsigned int month : 4;
    unsigned int year : 12;
};

int main()
{
    int d, m, y;

    printf("Введите день, месяц и год рождения: ");
    scanf("%d %d %d", &d, &m, &y);

    struct Date birthday = {d, m, y};

    printf("Дата рождения: %02u.%02u.%u\n", birthday.day, birthday.month, birthday.year);

    return 0;
}
```

### Результаты работы программы:

![](image-25.png)

## Задача 5: реализация двусвязного списка

### Постановка задачи:

Реализуйте структуру и функции для создания и наполнения двусвязного списка, а также функции для его обхода и распечатки:

• Прямой обход списка с выводом значений;

• Обратный обход списка с выводом значений.

### Математическая модель:

Каждый узел списка хранит значение data и указатели на предыдущий и следующий узлы. Структура List хранит указатели на начало и конец списка. Прямой обход идёт от head по next, обратный от tail по prev.

### Список идентификаторов:

| Имя переменной | Тип данных | Описание |
|---|---|---|
| data |int | Значение узла |
| prev | Node * | Предыдущий узел |
| next | Node * | Следующий узел |
| head | Node * | Первый узел списка |
| tail | Node * | Последний узел списка |
| list | List * | Указатель на список |
| value | int | Добавляемое значение |
| n | Node * | Новый узел |
| current | Node * | Текущий узел при обходе |
| lst | List | Список |
| count | int | Количество элементов |
| i | int | Счётчик цикла |

### Код программы:

```c
#include <stdio.h>
#include <stdlib.h>

typedef struct Node {
    int data;
    struct Node *prev;
    struct Node *next;
} Node;

typedef struct {
    Node *head;
    Node *tail;
} List;

void push_back(List *list, int value) {
    Node *n = malloc(sizeof(Node));
    n->data = value;
    n->next = NULL;
    n->prev = list->tail;

    if (list->tail) list->tail->next = n;
    else list->head = n;

    list->tail = n;
}

void print_list(List *list) {
    for (Node *current = list->head; current; current = current->next) {
        printf("%d ", current->data);
    }
}

void print_list_backward(List *list) {
    for (Node *current = list->tail; current; current = current->prev) {
        printf("%d ", current->data);
    }
}

int main() {
    List lst = {NULL, NULL};
    int count, value;

    printf("Введите количество элементов: ");
    scanf("%d", &count);
    printf("Введите элементы: ");
    for (int i = 0; i < count; i++) {
        scanf("%d", &value);
        push_back(&lst, value);
    }

    printf("Прямой обход: ");
    print_list(&lst);
    printf("\nОбратный обход: ");
    print_list_backward(&lst);
    return 0;
}
```

### Результаты работы программы:
![alt text](image-24.png)