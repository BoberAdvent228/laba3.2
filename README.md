Листинг программы:
import time
import sys
from collections import deque
from typing import List, Optional

class Node:
    __slots__ = ('value', 'next')

    def __init__(self, value: int):
        self.value = value
        self.next: Optional['Node'] = None

def solve_with_list(n: int, m: int, start_pos: int = 1) -> int:

    people = list(range(1, n + 1))
    current_idx = start_pos - 1

    while len(people) > 1:
        current_idx = (current_idx + m - 1) % len(people)
        people.pop(current_idx)

    return people[0]

def solve_with_linked_list(n: int, m: int, start_pos: int = 1) -> int:
    if n == 1:
        return 1

    head = Node(1)
    prev = head
    start_node = head if start_pos == 1 else None

    for i in range(2, n + 1):
        curr = Node(i)
        prev.next = curr
        prev = curr
        if i == start_pos:
            start_node = curr

    prev.next = head

    curr = prev
    while curr.next != start_node:
        curr = curr.next

    while curr.next != curr:
        steps = (m - 1) % n if m > n else m - 1
        for _ in range(steps):
            curr = curr.next
        curr.next = curr.next.next
        n -= 1

    return curr.value

def solve_math_pure(n: int, m: int) -> int:
    res = 0
    for i in range(1, n + 1):
        res = (res + m) % i
    return res + 1


def solve_part_a(n: int, m: int) -> int:
    return solve_math_pure(n, m)


def solve_part_b(n: int, m: int, target_last: int) -> int:

    standard_winner = solve_math_pure(n, m)

    start_pos = (target_last - standard_winner + n) % n + 1
    return start_pos

def compare_implementations(n: int, m: int):
    print(f"\n Сравнение производительности для N = {n}, M = {m}")
    print(f"{'Реализация':<25} {'Время (мс)':<15} {'Результат':<10}")
    print("-" * 55)

    start = time.perf_counter()
    res_list = solve_with_list(n, m, 1)
    t_list = (time.perf_counter() - start) * 1000

    start = time.perf_counter()
    res_linked = solve_with_linked_list(n, m, 1)
    t_linked = (time.perf_counter() - start) * 1000

    start = time.perf_counter()
    res_math = solve_part_a(n, m)
    t_math = (time.perf_counter() - start) * 1000

    print(f"{'Массив (list.pop)':<25} {t_list:<15.4f} {res_list:<10}")
    print(f"{'Связный список':<25} {t_linked:<15.4f} {res_linked:<10}")
    print(f"{'Математический (O(n))':<25} {t_math:<15.4f} {res_math:<10}")

if __name__ == "__main__":
    try:
        print("--- Решение задачи Иосифа Флавия ---")
        N_input = int(input("Введите общее количество человек N: "))
        M_input = int(input("Введите шаг счета M: "))

        if N_input <= 0 or M_input <= 0:
            print("Ошибка: N и M должны быть больше 0.")
            sys.exit(1)
        ans_a = solve_part_a(N_input, M_input)
        print(f"\na) Если счет начинался с 1-го человека, останется человек №: {ans_a}")

        L_input = int(input(f"\nВведите номер оставшегося человека L (от 1 до {N_input}) для части b: "))
        if not (1 <= L_input <= N_input):
            print(f"Ошибка: Номер оставшегося человека должен быть в диапазоне от 1 до {N_input}.")
            sys.exit(1)

        ans_b = solve_part_b(N_input, M_input, L_input)
        print(f"b) Чтобы остался человек № {L_input}, счет нужно начинать с человека №: {ans_b}")

        if N_input <= 20000:
            compare_implementations(N_input, M_input)
        else:
            print("\nN слишком велико для безопасного бенчмарка массива, тест производительности пропущен.")

    except ValueError:
        print("Ошибка: пожалуйста, вводите только целые числа.")
        sys.exit(1)

    print("\nАвтор: Мартынов Игорь Иванович, группа: 090301-ПОВа-о25")

  Результат:
  <img width="1062" height="697" alt="image" src="https://github.com/user-attachments/assets/c2ef9c55-0adf-4a48-9ce2-9c9a506e1989" />
