#include <iostream>
#include <vector>
#include <random>
#include <chrono>
#include <iomanip>
#include <limits>
#include <cmath>

using namespace std;

const int N = 100;

// Функция безопасного ввода целого числа
int readInt(const string& message) {
    int value;
    while (true) {
        cout << message;
        if (cin >> value) return value;
        cout << "Ошибка ввода. Введите целое число.\n";
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }
}

// Функция заполнения массива случайными числами от -99 до 99
void fillArray(vector<int>& arr) {
    static mt19937 generator(random_device{}());
    uniform_int_distribution<int> distribution(-99, 99);
    arr.resize(N);
    for (int i = 0; i < N; i++) arr[i] = distribution(generator);
}

// Функция вывода элементов массива
void printArray(const vector<int>& arr) {
    for (int i = 0; i < N; i++) {
        cout << setw(4) << arr[i];
        if ((i + 1) % 10 == 0) cout << '\n';
    }
    cout << '\n';
}

// Функция обмена двух элементов
void exchange(int& a, int& b) {
    int temp = a;
    a = b;
    b = temp;
}

// Функция пузырьковой сортировки
void bubbleSort(vector<int>& arr) {
    for (int i = 0; i < N - 1; i++) {
        for (int j = 0; j < N - i - 1; j++) {
            if (arr[j] > arr[j + 1]) exchange(arr[j], arr[j + 1]);
        }
    }
}

// Функция сортировки вставками
void insertionSort(vector<int>& arr) {
    for (int i = 1; i < N; i++) {
        int key = arr[i];
        int j = i - 1;
        while (j >= 0 && arr[j] > key) {
            arr[j + 1] = arr[j];
            j--;
        }
        arr[j + 1] = key;
    }
}

// Функция сортировки выбором
void selectionSort(vector<int>& arr) {
    for (int i = 0; i < N - 1; i++) {
        int minIndex = i;
        for (int j = i + 1; j < N; j++) {
            if (arr[j] < arr[minIndex]) minIndex = j;
        }
        exchange(arr[i], arr[minIndex]);
    }
}

// Функция шейкерной сортировки
void shakerSort(vector<int>& arr) {
    int left = 0, right = N - 1;
    bool swapped = true;
    while (left < right && swapped) {
        swapped = false;
        for (int i = left; i < right; i++) {
            if (arr[i] > arr[i + 1]) {
                exchange(arr[i], arr[i + 1]);
                swapped = true;
            }
        }
        right--;
        for (int i = right; i > left; i--) {
            if (arr[i - 1] > arr[i]) {
                exchange(arr[i - 1], arr[i]);
                swapped = true;
            }
        }
        left++;
    }
}

// Функция разбиения массива для быстрой сортировки
int partitionArray(vector<int>& arr, int low, int high) {
    int pivot = arr[high];
    int i = low - 1;
    for (int j = low; j < high; j++) {
        if (arr[j] <= pivot) {
            i++;
            exchange(arr[i], arr[j]);
        }
    }
    exchange(arr[i + 1], arr[high]);
    return i + 1;
}

// Функция быстрой сортировки
void quickSort(vector<int>& arr, int low, int high) {
    if (low < high) {
        int pivot = partitionArray(arr, low, high);
        quickSort(arr, low, pivot - 1);
        quickSort(arr, pivot + 1, high);
    }
}

// Функция проверки сортировки массива
bool isSorted(const vector<int>& arr) {
    for (int i = 1; i < N; i++)
        if (arr[i - 1] > arr[i]) return false;
    return true;
}

// Функция поиска минимального и максимального элементов
void findMinMax(const vector<int>& arr, int& minValue, int& maxValue) {
    minValue = arr[0];
    maxValue = arr[0];
    for (int i = 1; i < N; i++) {
        if (arr[i] < minValue) minValue = arr[i];
        if (arr[i] > maxValue) maxValue = arr[i];
    }
}

// Функция линейного поиска элемента
bool linearSearch(const vector<int>& arr, int value) {
    for (int i = 0; i < N; i++)
        if (arr[i] == value) return true;
    return false;
}

// Функция бинарного поиска элемента в отсортированном массиве
bool binarySearch(const vector<int>& arr, int value) {
    int left = 0, right = N - 1;
    while (left <= right) {
        int middle = (left + right) / 2;
        if (arr[middle] == value) return true;
        if (arr[middle] < value) left = middle + 1;
        else right = middle - 1;
    }
    return false;
}

// Функция подсчёта элементов меньше заданного числа
int countLess(const vector<int>& arr, int value) {
    int count = 0;
    for (int i = 0; i < N; i++) if (arr[i] < value) count++;
    return count;
}

// Функция подсчёта элементов больше заданного числа
int countGreater(const vector<int>& arr, int value) {
    int count = 0;
    for (int i = 0; i < N; i++) if (arr[i] > value) count++;
    return count;
}

// Функция поиска индексов элементов, равных заданному числу
vector<int> findIndexes(const vector<int>& arr, int value) {
    vector<int> indexes;
    for (int i = 0; i < N; i++) {
        if (arr[i] == value) indexes.push_back(i);
    }
    return indexes;
}

// Функция вывода найденных индексов
void printIndexes(const vector<int>& arr, int value) {
    vector<int> indexes = findIndexes(arr, value);
    if (indexes.empty()) cout << "совпадений нет";
    for (size_t i = 0; i < indexes.size(); i++) cout << indexes[i] << ' ';
    cout << "\nКоличество: " << indexes.size() << '\n';
}

// Функция измерения времени пузырьковой сортировки
 double measureBubble(const vector<int>& source) {
    const int repeats = 500;
    double total = 0;
    for (int i = 0; i < repeats; i++) {
        vector<int> copy = source;
        auto start = chrono::steady_clock::now();
        bubbleSort(copy);
        auto finish = chrono::steady_clock::now();
        total += chrono::duration<double, micro>(finish - start).count();
    }
    return total / repeats;
}

// Функция измерения времени сортировки вставками
double measureInsertion(const vector<int>& source) {
    const int repeats = 500;
    double total = 0;
    for (int i = 0; i < repeats; i++) {
        vector<int> copy = source;
        auto start = chrono::steady_clock::now();
        insertionSort(copy);
        auto finish = chrono::steady_clock::now();
        total += chrono::duration<double, micro>(finish - start).count();
    }
    return total / repeats;
}

// Функция измерения времени сортировки выбором
double measureSelection(const vector<int>& source) {
    const int repeats = 500;
    double total = 0;
    for (int i = 0; i < repeats; i++) {
        vector<int> copy = source;
        auto start = chrono::steady_clock::now();
        selectionSort(copy);
        auto finish = chrono::steady_clock::now();
        total += chrono::duration<double, micro>(finish - start).count();
    }
    return total / repeats;
}

// Функция измерения времени шейкерной сортировки
double measureShaker(const vector<int>& source) {
    const int repeats = 500;
    double total = 0;
    for (int i = 0; i < repeats; i++) {
        vector<int> copy = source;
        auto start = chrono::steady_clock::now();
        shakerSort(copy);
        auto finish = chrono::steady_clock::now();
        total += chrono::duration<double, micro>(finish - start).count();
    }
    return total / repeats;
}

// Функция измерения времени быстрой сортировки
double measureQuick(const vector<int>& source) {
    const int repeats = 500;
    double total = 0;
    for (int i = 0; i < repeats; i++) {
        vector<int> copy = source;
        auto start = chrono::steady_clock::now();
        quickSort(copy, 0, N - 1);
        auto finish = chrono::steady_clock::now();
        total += chrono::duration<double, micro>(finish - start).count();
    }
    return total / repeats;
}

// Функция сравнения времени выполнения сортировок
void compareSorts(const vector<int>& arr) {
    cout << fixed << setprecision(4);
    cout << "\nВремя сортировок (мкс):\n";
    cout << "Пузырьковая: " << measureBubble(arr) << '\n';
    cout << "Вставками:   " << measureInsertion(arr) << '\n';
    cout << "Выбором:     " << measureSelection(arr) << '\n';
    cout << "Шейкерная:   " << measureShaker(arr) << '\n';
    cout << "Быстрая:     " << measureQuick(arr) << '\n';
}

// Функция поиска минимума и максимума в исходном и отсортированном массивах
void minMaxTask(const vector<int>& arr, const vector<int>& sorted) {
    int minValue, maxValue;
    findMinMax(arr, minValue, maxValue);
    cout << "Минимум исходного массива: " << minValue << '\n';
    cout << "Максимум исходного массива: " << maxValue << '\n';
    cout << "Минимум отсортированного массива: " << sorted[0] << '\n';
    cout << "Максимум отсортированного массива: " << sorted[N - 1] << '\n';

    // Измеряем время поиска min и max в исходном массиве
    const int repeats = 10000;
    int tempMin = 0, tempMax = 0;
    auto start = chrono::steady_clock::now();
    for (int i = 0; i < repeats; i++) findMinMax(arr, tempMin, tempMax);
    auto finish = chrono::steady_clock::now();
    double unsortedTime = chrono::duration<double, micro>(finish - start).count() / repeats;

    // В отсортированном массиве min и max находятся на краях
    start = chrono::steady_clock::now();
    for (int i = 0; i < repeats; i++) {
        tempMin = sorted[0];
        tempMax = sorted[N - 1];
    }
    finish = chrono::steady_clock::now();
    double sortedTime = chrono::duration<double, micro>(finish - start).count() / repeats;

    cout << fixed << setprecision(4);
    cout << "Время поиска в исходном массиве: " << unsortedTime << " мкс\n";
    cout << "Время получения min и max в отсортированном массиве: " << sortedTime << " мкс\n";
}

// Функция выполнения задания со средним значением min и max
void averageTask(const vector<int>& arr, const vector<int>& sorted) {
    int minValue, maxValue;
    findMinMax(arr, minValue, maxValue);
    double average = (minValue + maxValue) / 2.0;
    int roundedAverage = static_cast<int>(round(average));
    cout << "Среднее значение min и max: " << average << '\n';
    cout << "Округлённое значение: " << roundedAverage << '\n';
    cout << "Индексы в исходном массиве: ";
    printIndexes(arr, roundedAverage);
    cout << "Индексы в отсортированном массиве: ";
    printIndexes(sorted, roundedAverage);

    // Измеряем время поиска индексов без вывода на экран
    const int repeats = 10000;
    volatile int result = 0;
    auto start = chrono::steady_clock::now();
    for (int i = 0; i < repeats; i++)
        result += static_cast<int>(findIndexes(arr, roundedAverage).size());
    auto finish = chrono::steady_clock::now();
    double timeOriginal = chrono::duration<double, micro>(finish - start).count() / repeats;

    start = chrono::steady_clock::now();
    for (int i = 0; i < repeats; i++)
        result += static_cast<int>(findIndexes(sorted, roundedAverage).size());
    finish = chrono::steady_clock::now();
    double timeSorted = chrono::duration<double, micro>(finish - start).count() / repeats;
    cout << fixed << setprecision(4);
    cout << "Время поиска индексов в исходном массиве: " << timeOriginal << " мкс\n";
    cout << "Время поиска индексов в отсортированном массиве: " << timeSorted << " мкс\n";
}

// Функция выполнения задания по подсчёту элементов меньше a и больше b
void rangeTask(const vector<int>& arr) {
    int a = readInt("Введите a: ");
    int b = readInt("Введите b: ");
    cout << "Элементов меньше a: " << countLess(arr, a) << '\n';
    cout << "Элементов больше b: " << countGreater(arr, b) << '\n';
}

// Функция сравнения линейного и бинарного поиска
void searchTask(const vector<int>& arr, const vector<int>& sorted) {
    int value = readInt("Введите число для поиска: ");
    cout << (linearSearch(arr, value) ? "Линейный поиск: найдено\n" : "Линейный поиск: не найдено\n");
    cout << (binarySearch(sorted, value) ? "Бинарный поиск: найдено\n" : "Бинарный поиск: не найдено\n");
    const int repeats = 10000;
    volatile int result = 0;
    auto start = chrono::steady_clock::now();
    for (int i = 0; i < repeats; i++) result += linearSearch(arr, value);
    auto finish = chrono::steady_clock::now();
    double linearTime = chrono::duration<double, micro>(finish - start).count() / repeats;
    start = chrono::steady_clock::now();
    for (int i = 0; i < repeats; i++) result += binarySearch(sorted, value);
    finish = chrono::steady_clock::now();
    double binaryTime = chrono::duration<double, micro>(finish - start).count() / repeats;
    cout << fixed << setprecision(4);
    cout << "Время линейного поиска: " << linearTime << " мкс\n";
    cout << "Время бинарного поиска: " << binaryTime << " мкс\n";
}

// Функция обмена элементов по индексам с измерением времени
void swapTask(vector<int>& arr) {
    int first = readInt("Введите первый индекс (0-99): ");
    int second = readInt("Введите второй индекс (0-99): ");
    if (first < 0 || first >= N || second < 0 || second >= N) {
        cout << "Неверные индексы.\n";
        return;
    }
    auto start = chrono::steady_clock::now();
    exchange(arr[first], arr[second]);
    auto finish = chrono::steady_clock::now();
    cout << "Элементы поменяны местами. Время: "
         << chrono::duration<double, nano>(finish - start).count() << " нс\n";
}

// Индивидуальное задание № 9: замена элементов, кратных трём, нулями
void individualTask(vector<int> arr) {
    int count = 0;
    for (int i = 0; i < N; i++) {
        if (arr[i] % 3 == 0) {
            arr[i] = 0;
            count++;
        }
    }
    cout << "Массив после замен:\n";
    printArray(arr);
    cout << "Количество замен: " << count << '\n';
}

// Главная функция программы с меню
int main() {
    vector<int> numbers;
    fillArray(numbers);
    vector<int> sorted = numbers;
    quickSort(sorted, 0, N - 1);
    int choice;

    do {
        cout << "\n========== МЕНЮ ЛАБОРАТОРНОЙ РАБОТЫ ==========\n";
        cout << "1. Показать исходный массив\n";
        cout << "2. Показать отсортированный массив\n";
        cout << "3. Сравнить время сортировок\n";
        cout << "4. Найти минимум и максимум\n";
        cout << "5. Среднее min и max и индексы совпадений\n";
        cout << "6. Подсчитать элементы меньше a и больше b\n";
        cout << "7. Линейный и бинарный поиск\n";
        cout << "8. Обменять два элемента\n";
        cout << "9. Индивидуальное задание № 9\n";
        cout << "10. Создать новый массив\n";
        cout << "0. Выход\n";
        choice = readInt("Выберите пункт: ");

        switch (choice) {
            case 1:
                printArray(numbers);
                break;
            case 2:
                printArray(sorted);
                break;
            case 3:
                compareSorts(numbers);
                break;
            case 4:
                minMaxTask(numbers, sorted);
                break;
            case 5:
                averageTask(numbers, sorted);
                break;
            case 6:
                rangeTask(numbers);
                break;
            case 7:
                searchTask(numbers, sorted);
                break;
            case 8:
                swapTask(numbers);
                sorted = numbers;
                quickSort(sorted, 0, N - 1);
                break;
            case 9:
                individualTask(numbers);
                break;
            case 10:
                fillArray(numbers);
                sorted = numbers;
                quickSort(sorted, 0, N - 1);
                cout << "Создан новый массив.\n";
                break;
            case 0:
                cout << "Работа программы завершена.\n";
                break;
            default:
                cout << "Такого пункта нет.\n";
        }
    } while (choice != 0);
    return 0;
}
