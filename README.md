# Индивидуальное задание к работе 10

## Условие задачи
Вариант 6 . Составьте программу, которая для заданной пользователем фигуры, например равнобедренный треугольник , предлагает меню выбора одной из операций:

рассчитать площадь;
вывести определение фигуры;
нарисовать фигуру.
## 1. Реализация программы

### Код программы
```c
#define _CRT_SECURE_NO_DEPRECATE
#include <stdio.h>
#include <stdlib.h>
#define _USE_MATH_DEFINES
#include <math.h>
#include <stdio.h>

float area_isosceles_triangle(float base, float height) {
    return 0.5 * base * height; 
}


void print_definition() {
    printf("\nОпределение равнобедренного треугольника:\n");
    printf("Равнобедренный треугольник - это треугольник, у которого\n");
    printf("две стороны равны между собой. Равные стороны называются\n");
    printf("боковыми, а третья сторона - основанием.\n"); 
}


void draw_isosceles_triangle(int height, char symbol) {
    printf("\n");
    for (int i = 0; i < height; i++) {
       
        for (int j = 0; j < height - i - 1; j++) {
            printf(" ");
        }
       
        for (int k = 0; k < 2 * i + 1; k++) {
            printf("%c", symbol);
        }
        printf("\n");
    }
}

void get_parameters(float* base, float* height) {
    printf("Основание треугольника: %.2f\n", *base);
    printf("Высота треугольника: %.2f\n", *height);

    float side = sqrt(pow(*base / 2, 2) + pow(*height, 2));
    printf("Боковая сторона: %.2f\n", side);
}

float compare_triangles(float base1, float height1, float base2, float height2) {
    float area1 = area_isosceles_triangle(base1, height1);
    float area2 = area_isosceles_triangle(base2, height2);
    return area1 - area2;
}

int main() {
    int choice;
    float base, height;
    char symbol = '*';

    printf("Программа для работы с равнобедренным треугольником\n");

    
    printf("Введите основание треугольника: ");
    scanf("%f", &base);
    printf("Введите высоту треугольника: ");
    scanf("%f", &height);

    do {
        printf("\n=== МЕНЮ ===\n");
        printf("1) Рассчитать площадь\n");
        printf("2) Вывести определение фигуры\n");
        printf("3) Нарисовать фигуру\n");
        printf("4) Показать параметры фигуры\n");
        printf("5) Сравнить с другим треугольником\n");
        printf("6) Изменить символ для рисования\n");
        printf("0) Выход\n");
        printf("Выберите операцию: ");
        scanf("%d", &choice);

        switch (choice) {
        case 1: {
            float area = area_isosceles_triangle(base, height);
            printf("Площадь равнобедренного треугольника: %.2f\n", area);
            break;
        }
        case 2:
            print_definition();
            break;
        case 3:
            draw_isosceles_triangle((int)height, symbol);
            break;
        case 4:
            get_parameters(&base, &height);
            break;
        case 5: {
            float base2, height2;
            printf("Введите основание второго треугольника: ");
            scanf("%f", &base2);
            printf("Введите высоту второго треугольника: ");
            scanf("%f", &height2);

            float difference = compare_triangles(base, height, base2, height2);
            if (difference > 0) {
                printf("Первый треугольник больше на %.2f\n", difference);
            }
            else if (difference < 0) {
                printf("Второй треугольник больше на %.2f\n", -difference);
            }
            else {
                printf("Треугольники равны по площади\n");
            }
            break;
        }
        case 6:
            printf("Введите символ для рисования: ");
            scanf(" %c", &symbol);
            printf("Символ изменен на: %c\n", symbol);
            break;
        case 0:
            printf("Выход из программы.\n");
            break;
        default:
            printf("Неверный выбор. Попробуйте снова.\n");
        }
    } while (choice != 0);

    return 0;
}
```

## 2. Результаты работы программы

<img width="979" height="265" alt="image" src="https://github.com/user-attachments/assets/a6c9a599-5001-4085-b361-061ba09afc6c" />
<img width="962" height="261" alt="image" src="https://github.com/user-attachments/assets/740dbd84-f133-484e-9fda-476b0da3e709" />


## 3. Информация о разработчике

Донцов Кирилл, группа бИЦ-251.
