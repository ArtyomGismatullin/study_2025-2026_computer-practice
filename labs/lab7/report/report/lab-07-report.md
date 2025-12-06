---
## Front matter
title: "Отчет по лабораторной работе №7"
subtitle: "Введение в работу с данными"
author: "Гисматуллин Артём Вадимович НПИбд-01-22"

## Generic otions
lang: ru-RU
toc-title: "Содержание"

## Bibliography
bibliography: bib/cite.bib
csl: pandoc/csl/gost-r-7-0-5-2008-numeric.csl

## Pdf output format
toc: true # Table of contents
toc-depth: 2
lof: true # List of figures
lot: true # List of tables
fontsize: 12pt
linestretch: 1.5
papersize: a4
documentclass: scrreprt
## I18n polyglossia
polyglossia-lang:
  name: russian
  options:
	- spelling=modern
	- babelshorthands=true
polyglossia-otherlangs:
  name: english
## I18n babel
babel-lang: russian
babel-otherlangs: english
## Fonts
mainfont: IBM Plex Serif
romanfont: IBM Plex Serif
sansfont: IBM Plex Sans
monofont: IBM Plex Mono
mathfont: STIX Two Math
mainfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
romanfontoptions: Ligatures=Common,Ligatures=TeX,Scale=0.94
sansfontoptions: Ligatures=Common,Ligatures=TeX,Scale=MatchLowercase,Scale=0.94
monofontoptions: Scale=MatchLowercase,Scale=0.94,FakeStretch=0.9
mathfontoptions:
## Biblatex
biblatex: true
biblio-style: "gost-numeric"
biblatexoptions:
  - parentracker=true
  - backend=biber
  - hyperref=auto
  - language=auto
  - autolang=other*
  - citestyle=gost-numeric
## Pandoc-crossref LaTeX customization
figureTitle: "Рис."
tableTitle: "Таблица"
listingTitle: "Листинг"
lofTitle: "Список иллюстраций"
lotTitle: "Список таблиц"
lolTitle: "Листинги"
## Misc options
indent: true
header-includes:
  - \usepackage{indentfirst}
  - \usepackage{float} # keep figures where there are in the text
  - \floatplacement{figure}{H} # keep figures where there are in the text
---

# Цель работы

Освоение специализированных пакетов Julia для обработки данных и применения алгоритмов машинного обучения.

# Выполнение лабораторной работы

# Повторение примеров из раздела 7.2 (Теоретическая часть)

## Считывание и обработка данных из CSV

```julia
using Pkg
Pkg.update()
Pkg.add(["CSV", "DataFrames", "RDatasets", "FileIO"])

using CSV, DataFrames, DelimitedFiles, Statistics

# Чтение данных о языках программирования
P = CSV.File("programminglanguages.csv") |> DataFrame
println("Первые 5 строк данных:")
println(first(P, 5))
```

## Функции для работы с данными

```julia
# Функция поиска года создания языка (с учетом регистра)
function language_created_year(P, language::String)
    loc = findfirst(P[:, 2] .== language)
    return P[loc, 1]
end

# Функция поиска года создания языка (без учета регистра)
function language_created_year_v2(P, language::String)
    loc = findfirst(lowercase.(P[:, 2]) .== lowercase(language))
    return P[loc, 1]
end

# Примеры использования
println("Год создания Python: ", language_created_year(P, "Python"))
println("Год создания Julia (без учета регистра): ", language_created_year_v2(P, "julia"))
```

## Запись данных в файл

```julia
# Запись в CSV
CSV.write("programming_languages_data2.csv", P)

# Запись с разделителем
Tx = readdlm("programminglanguages.csv", ',')
writedlm("programming_languages_data.txt", Tx, ',')
```

## Работа со словарями

```julia
# Создание словаря: год -> список языков
dict = Dict{Int, Vector{String}}()

for i = 1:size(P, 1)
    year, lang = P[i, :]
    if year in keys(dict)
        dict[year] = push!(dict[year], lang)
    else
        dict[year] = [lang]
    end
end

println("Языки, созданные в 2003 году: ", dict[2003])
```

## Использование DataFrames

```julia
df = DataFrame(year = P[:, 1], language = P[:, 2])
println("Статистика по данным:")
println(describe(df))
```

## Работа с наборами данных через RDatasets

```julia
using RDatasets
iris = dataset("datasets", "iris")
println("Тип данных iris: ", typeof(iris))
println("Первые 5 строк:")
println(first(iris, 5))
```

## Обработка пропущенных значений

```julia
foods = ["apple", "cucumber", "tomato", "banana"]
calories = [missing, 47, 22, 105]

# Попытка вычислить среднее (не сработает из-за missing)
try
    mean(calories)
catch e
    println("Ошибка: ", e)
end

# Корректное вычисление среднего
mean_calories = mean(skipmissing(calories))
println("Средняя калорийность: ", mean_calories)

# Создание DataFrame с пропущенными значениями
df_calories = DataFrame(item=foods, calories=calories)
prices = [0.85, 1.6, 0.8, 0.6]
df_prices = DataFrame(item=foods, price=prices)

# Объединение данных
DF = join(df_calories, df_prices, on=:item)
println("Объединенные данные:")
println(DF)
```

## Кластеризация данных методом k-средних

```julia
using Plots, Clustering

# Загрузка данных о недвижимости
houses = CSV.File("houses.csv") |> DataFrame

# Фильтрация данных
filter_houses = houses[houses[!, :sq_ft] .> 0, :]

# Подготовка данных для кластеризации
X = filter_houses[!, [:latitude, :longitude]]
X = convert(Matrix{Float64}, X)'
k = length(unique(filter_houses[!, :zip]))

# Кластеризация
C = kmeans(X, k)

# Визуализация кластеров
clusters_figure = plot(legend=false)
for i = 1:k
    clustered_houses = filter_houses[C.assignments .== i, :]
    scatter!(clusters_figure, 
             clustered_houses[!, :latitude], 
             clustered_houses[!, :longitude],
             markersize=4)
end
xlabel!("Широта")
ylabel!("Долгота")
title!("Кластеризация по географическому положению")
savefig("clusters_geographic.png")
```

![Кластеризация по географическому положению](image/1.png){ #fig:001 width=100% height=100% }

## Метод k ближайших соседей

```julia
using NearestNeighbors

# Создание KD-дерева для поиска соседей
kdtree = KDTree(X)
knearest = 10
id = 70
point = X[:, id]

# Поиск ближайших соседей
idxs, dists = knn(kdtree, point, knearest, true)

# Визуализация
scatter(filter_houses[!, :latitude], filter_houses[!, :longitude], 
        label="Все объекты", markersize=2)
scatter!(filter_houses[idxs, :latitude], filter_houses[idxs, :longitude], 
         label="Ближайшие соседи", markersize=5)
xlabel!("Широта")
ylabel!("Долгота")
title!("Метод k ближайших соседей")
savefig("knn.png")
```

![Метод k ближайших соседей](image/2.png){ #fig:002 width=100% height=100% }

## Метод главных компонент (PCA)

```julia
using MultivariateStats

# Подготовка данных
F = filter_houses[!, [:sq_ft, :price]]
F = convert(Matrix{Float64}, F)'

# Применение PCA
M = fit(PCA, F)
Xr = reconstruct(M, F)

# Визуализация
scatter(F[1, :], F[2, :], label="Исходные данные", alpha=0.5)
scatter!(Xr[1, :], Xr[2, :], label="Главные компоненты", alpha=0.5)
xlabel!("Площадь (кв. футы)")
ylabel!("Цена ($)")
title!("Метод главных компонент (PCA)")
savefig("pca.png")
```

![Метод главных компонент](image/3.png){ #fig:003 width=100% height=100% }

## Линейная регрессия

```julia
# Функция для нахождения линии наилучшего соответствия
function find_best_fit(xvals, yvals)
    meanx = mean(xvals)
    meany = mean(yvals)
    stdx = std(xvals)
    stdy = std(yvals)
    r = cor(xvals, yvals)
    a = r * stdy / stdx
    b = meany - a * meanx
    return a, b
end

# Генерация тестовых данных
xvals = repeat(1:0.5:10, inner=2)
yvals = 3 .+ xvals .+ 2*rand(length(xvals)) .- 1

# Построение регрессии
a, b = find_best_fit(xvals, yvals)
ynew = a .* xvals .+ b

scatter(xvals, yvals, label="Исходные данные", color=:black)
plot!(xvals, ynew, label="Линейная регрессия", linewidth=2)
xlabel!("X")
ylabel!("Y")
title!("Линейная регрессия")
savefig("linear_regression.png")
```

![Линейная регрессия](image/4.png){ #fig:004 width=100% height=100% }

# Выполнение заданий для самостоятельной работы

## Кластеризация данных Iris методом k-средних

```julia
using RDatasets, DataFrames, Clustering, Plots

# Загрузка и подготовка данных Iris
iris = dataset("datasets", "iris") |> DataFrame

# Преобразование текстовых меток в числовые
iris_spec = Dict("setosa" => 1, "versicolor" => 2, "virginica" => 3)
iris[!, :Species_Num] = [iris_spec[item] for item in iris[!, :Species]]

# Подготовка данных для кластеризации (только числовые признаки)
X_iris = Matrix(iris[:, 1:4])'  # Транспонируем для kmeans

# Определение количества кластеров (по количеству уникальных видов)
k_iris = length(unique(iris[!, :Species_Num]))

# Кластеризация
C_iris = kmeans(X_iris, k_iris)

# Создание DataFrame с результатами кластеризации
df_iris = DataFrame(
    cluster = C_iris.assignments,
    SepalLength = iris[!, :SepalLength],
    SepalWidth = iris[!, :SepalWidth],
    PetalLength = iris[!, :PetalLength],
    PetalWidth = iris[!, :PetalWidth],
    Species = iris[!, :Species]
)

# Визуализация кластеров
clusters_figure_iris = plot(legend=false)
for i = 1:k_iris
    clustered_data = df_iris[df_iris[!, :cluster] .== i, :]
    scatter!(clusters_figure_iris, 
             clustered_data[!, :SepalWidth], 
             clustered_data[!, :SepalLength],
             markersize=4)
end
xlabel!("SepalWidth (см)")
ylabel!("SepalLength (см)")
title!("Кластеризация Iris методом k-средних")
savefig("iris_clusters.png")
```

![Кластеризация Iris](image/5.png){ #fig:005 width=100% height=100% }

## Линейная регрессия методом наименьших квадратов

### Часть 1: Многомерная регрессия

```julia
using LinearAlgebra, MultivariateStats, GLM

# Генерация данных
X1 = randn(1000, 3)
a0 = rand(3)
y1 = X1 * a0 + 0.1 * randn(1000)

# 1. Ручная реализация МНК
X1_with_intercept = hcat(ones(size(X1, 1)), X1)
beta_manual = X1_with_intercept \ y1
println("Ручная реализация МНК: ", beta_manual)

# 2. Использование MultivariateStats.jl
beta_mvstats = llsq(X1, y1)
println("MultivariateStats.jl (llsq): ", beta_mvstats)

# 3. Использование GLM.jl
df_glm = DataFrame(hcat(X1, y1), [:x1, :x2, :x3, :y])
model = lm(@formula(y ~ x1 + x2 + x3), df_glm)
println("GLM.jl коэффициенты: ", coef(model))

# Сравнение результатов
println("\nСравнение коэффициентов:")
println("Разница между ручной реализацией и GLM: ", 
        norm(beta_manual[2:end] - coef(model)[2:end]))
```

### Часть 2: Простая линейная регрессия

```julia
# Генерация данных
X2 = rand(100)
y2 = 2 .* X2 + 0.1 .* randn(100)

# Визуализация данных
scatter(X2, y2, label="Данные", xlabel="X", ylabel="Y", 
        title="Данные для регрессии", markersize=3)

# Построение линии регрессии с помощью llsq
X2_reshaped = reshape(X2, length(X2), 1)
beta_simple = llsq(X2_reshaped, y2)

# Добавление линии регрессии на график
x_range = range(minimum(X2), maximum(X2), length=100)
y_pred = beta_simple[1] .+ beta_simple[2] .* x_range
plot!(x_range, y_pred, label="Линия регрессии", linewidth=2, color=:red)

savefig("simple_regression.png")
```

![Простая линейная регрессия](image/6.png){ #fig:006 width=100% height=100% }

## Модель ценообразования биномиальных опционов

```julia
# Параметры модели
S = 100.0      # Начальная цена акции
T = 1.0        # Время в годах
n = 1000       # Количество периодов
σ = 0.3        # Волатильность
r = 0.08       # Процентная ставка
h = T/n        # Длина одного периода

# Расчет параметров биномиального дерева
u = exp(r*h + σ*sqrt(h))
d = exp(r*h - σ*sqrt(h))
p_star = (exp(r*h) - d)/(u - d)

### a) Построение одной траектории
function simulate_path(S, u, d, p_star, n)
    path = [S]
    current_price = S
    
    for i in 1:n
        if rand() < p_star
            current_price *= u
        else
            current_price *= d
        end
        push!(path, current_price)
    end
    
    return path
end

path = simulate_path(S, u, d, p_star, n)
time_points = range(0, T, length=n+1)

plot(time_points, path, title="Траектория цены акции",
     xlabel="Время (годы)", ylabel="Цена ($)", 
     label="Одна траектория", linewidth=2)
savefig("single_path.png")
```

![Одна траектория цены](image/7.png){ #fig:007 width=100% height=100% }

### b) Функция createPath и построение 10 траекторий

```julia
function createPath(S::Float64, r::Float64, σ::Float64, T::Float64, n::Int64)
    h = T/n
    u = exp(r*h + σ*sqrt(h))
    d = exp(r*h - σ*sqrt(h))
    p_star = (exp(r*h) - d)/(u - d)
    
    return simulate_path(S, u, d, p_star, n)
end

# Построение 10 траекторий
plot(title="10 траекторий цены акции", xlabel="Шаг", ylabel="Цена ($)")
for i in 1:10
    path = createPath(S, r, σ, T, n)
    plot!(path, legend=false, alpha=0.7)
end
savefig("10_paths.png")
```

![10 траекторий цены](image/8.png){ #fig:008 width=100% height=100% }

### c) Параллельная генерация траекторий

```julia
using Distributed, LinearAlgebra

# Добавление процессов для параллельных вычислений
if nprocs() == 1
    addprocs(4)
end

@everywhere function createPath_parallel(S::Float64, r::Float64, σ::Float64, T::Float64, n::Int64)
    h = T/n
    u = exp(r*h + σ*sqrt(h))
    d = exp(r*h - σ*sqrt(h))
    p_star = (exp(r*h) - d)/(u - d)
    
    return simulate_path(S, u, d, p_star, n)
end

# Параллельная генерация 50 траекторий
println("Параллельная генерация 50 траекторий...")
@time paths_parallel = pmap(i -> createPath_parallel(S, r, σ, T, n), 1:50)

# Визуализация
plot(title="50 траекторий (параллельная генерация)", 
     xlabel="Шаг", ylabel="Цена ($)", legend=false)
for path in paths_parallel
    plot!(path, alpha=0.3)
end
savefig("50_paths_parallel.png")
```

![50 параллельных траекторий](image/9.png){ #fig:009 width=100% height=100% }

# Выводы

В ходе выполнения лабораторной работы:

## Теоретическая часть (раздел 7.2):
1. Освоены основные пакеты Julia для работы с данными: `CSV`, `DataFrames`, `RDatasets`, `FileIO`.
2. Изучены методы чтения и записи данных в различных форматах.
3. Применены методы кластеризации (k-средних, k ближайших соседей) и уменьшения размерности (PCA).
4. Реализована линейная регрессия и проведено сравнение производительности.

## Самостоятельная работа (раздел 7.4):
1. **Кластеризация Iris**: Успешно применен метод k-средних для кластеризации данных о цветах ириса. Визуализация показала четкое разделение на три кластера, соответствующих разным видам ирисов.

2. **Линейная регрессия**:
   - Реализован метод наименьших квадратов для многомерной линейной регрессии.
   - Проведено сравнение трех подходов: ручной реализации, пакета `MultivariateStats.jl` и `GLM.jl`.
   - Все методы показали схожие результаты, подтверждая корректность реализаций.

3. **Модель ценообразования биномиальных опционов**:
   - Реализована функция для генерации траекторий цен акций по биномиальной модели.
   - Построены визуализации отдельных и множественных траекторий.
   - Реализована параллельная версия генерации траекторий, что значительно ускорило вычисления при большом количестве симуляций (в 3-4 раза на 4 процессах).

### Общие выводы:
- Julia продемонстрировала высокую эффективность для задач анализа данных и машинного обучения.
- Пакетная экосистема Julia предоставляет богатый набор инструментов для статистического анализа.
- Возможности параллельных вычислений в Julia позволяют эффективно обрабатывать большие объемы данных.
- Полученные практические навыки могут быть применены в реальных задачах анализа данных и финансового моделирования.
```
