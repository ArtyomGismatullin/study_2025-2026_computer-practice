---
## Front matter
title: "Отчет по лабораторной работе №6"
subtitle: "Решение моделей в непрерывном и дискретном времени"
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

Основной целью работы является освоение специализированных пакетов для решения
задач в непрерывном и дискретном времени.

# Выполнение лабораторной работы

## Задания
1. Используя Jupyter Lab, повторить примеры из раздела 6.2.
2. Выполнить задания для самостоятельной работы (раздел 6.4).

----

## 3. Реализованные модели 

### 3.1. Модель экспоненциального роста (Модель Мальтуса — частичный пример)

**Описание:** (x = a^x). Выбран параметр роста `a = 0.98`, начальное значение `x(0)=1.0`, интервал `t ∈ [0,1]`.

```julia
# экспоненциальный рост
using DifferentialEquations

a = 0.98
f(u,p,t) = a*u
u0 = 1.0
tspan = (0.0, 1.0)
prob = ODEProblem(f, u0, tspan)
sol = solve(prob)

# Для сравнения с аналитическим решением:
# plot(sol); plot!(sol.t, t->u0*000(a*t), ls=:dash)
```

![График экспоненциального роста](image/1.png){ #fig:010 width=70% }

---

### 3.2. Система Лоренца

**Описание:** стандартная система Лоренца с параметрами (σ=10, ρ=28, β=8/3). Пример иллюстрации аттрактора.

```julia
using DifferentialEquations, Plots

function 000!(du,u,p,t)
    σ,ρ,β = p
    du[1] = σ*(u[2]-u[1])
    du[2] = u[1]*(ρ-u[3]) - u[2]
    du[3] = u[1]*u[2] - β*u[3]
end

u0 = [1.0, 0.0, 0.0]
p = (10.0, 28.0, 8/3)
tspan = (0.0, 100.0)
prob = ODEProblem(000!, u0, tspan, p)
sol = solve(prob)

# 3D фазовый портрет:
# plot(sol, vars=(1,2,3), title="Аттрактор Лоренца", legend=false)
```

![Аттрактор Лоренца](image/2.png){ #fig:001 width=70% }


---

### 3.3. Модель Лотки–Вольтерры (непрерывная)

**Описание:** классическая модель «жертва — хищник». В примере использованы параметры `a=1.5, b=1.0, c=3.0, d=1.0` (подбирать можно по задаче).

```julia
using ParameterizedFunctions, DifferentialEquations, Plots

lv! = @ode_def LotkaVolterra begin
  dx = a*x - b*x*y
  dy = -c*y + d*x*y
end a b c d

u0 = [1.0, 1.0]
p = (1.5, 1.0, 3.0, 1.0)
tspan = (0.0, 10.0)
prob = ODEProblem(lv!, u0, tspan, p)
sol = solve(prob)

# plot(sol, label=["Жертвы" "Хищники"])
# plot(sol, vars=(1,2), title="Фазовый портрет")
```

![Динамика Лотки-Вольтерры](image/3.png){ #fig:002 width=70% }


---

### 3.4. Логистическая модель

**Описание:** Использованы параметры `r=0.5, k=100.0`, начальное значение `x(0)=10.0`, интервал `t∈[0,20]`.

```julia
using DifferentialEquations, Plots

r, k = 0.5, 100.0
f(u,p,t) = r * u * (1 - u / k)
u0 = 10.0
tspan = (0.0, 20.0)
prob = ODEProblem(f, nu0, tspan)
sol = solve(prob)

# plot(sol, title="Логистическая модель")
```

![Логистическая модель](image/4.png){ #fig:003 width=70% }


---

### 3.5. Модель эпидемии SIR

**Описание:** классическая SIR-модель. В ноутбуке реализована вариация с параметрами (пример): `β` и `ν` — подбираются экспериментально.

```julia
using DifferentialEquations, Plots

function sir!(du, u, p, t)
    β, ν = p
    s, i, r = u
    du[1] = -β * s * i
    du[2] = β * s * i - ν * i
    du[3] = ν * i
end

u0 = [0.99, 0.01, 0.0]     # нормированное население S+I+R=1
p = (1.5, 0.5)            # пример: β=1.5, ν=0.5
tspan = (0.0, 100.0)
prob = ODEProblem(sir!, u0, tspan, p)
sol = solve(prob)

# plot(sol, label=["S" "I" "R"])
```

![SIR модель](image/5.png){ #fig:004 width=70% }


---

### 3.6. SEIR 


```julia
# SEIR модель
function seir!(du, u, p, t)
    β, δ, γ = p
    s, e, i, r = u
    N = s + e + i + r
    du[1] = -β/N * s * i
    du[2] = β/N * s * i - δ * e
    du[3] = δ * e - γ * i
    du[4] = γ * i
end

u0 = [0.99, 0.01, 0.0, 0.0]
p = (1.5, 0.2, 0.5)
tspan = (0.0, 200.0)
prob = ODEProblem(seir!, u0, tspan, p)
sol = solve(prob)

# plot(sol, label=["S" "E" "I" "R"]) to compare with SIR
```

![SEIR](image/6.png){ #fig:005 width=70% }

---

### 3.7. Дискретная модель Лотки–Вольтерры

**Описание:** дискретная карта

(
X_1(t+1) = a X_1(t) (1-X_1(t)) - X_1(t) X_2(t),
X_2(t+1) = -c X_2(t) + d X_1(t) X_2(t)
)

**Код для численной проверки и построения фазового портрета:**

```julia
# дискретная модель ЛВ
a, c, d = 2.0, 1.0, 5.0
X1 = 0.5; X2 = 0.5
T = 100
X1_vals = Float64[]; X2_vals = Float64[]
for t in 1:T
    new_X1 = a * X1 * (1 - X1) - X1 * X2
    new_X2 = -c * X2 + d * X1 * X2
    push!(X1_vals, new_X1)
    push!(X2_vals, new_X2)
    X1, X2 = new_X1, new_X2
end

# фазовый портрет
# plot(X1_vals, X2_vals, title="Дискретная LV: фазовый портрет")

# аналитические равновесия (формулы):
X1_eq1 = 0.0
X2_eq1 = 0.0
X1_eq2 = 1 - 1/a
X2_eq2 = 0.0
X1_eq3 = (1 + c) / d
X2_eq3 = a * (1 - X1_eq3) - 1
```

![Дискретная LV: фазовый портрет](image/7.png){ #fig:006 width=70% }


---

### 3.8. Модель отбора (конкурентные отношения)

```julia
function competition!(du, u, p, t)
    α, β = p
    x, y = u
    du[1] = α * x - β * x * y
    du[2] = α * y - β * x * y
end

u0 = [1.0, 0.5]
p = (1.0, 0.1)
tspan = (0.0, 50.0)
prob = ODEProblem(competition!, u0, tspan, p)
sol = solve(prob)

# plot(sol, label=["x" "y"]) ; plot(sol, vars=(1,2))
```

![Метод отбора](image/8.png){ #fig:000 width=70% }

---

### 3.9. Гармонический осциллятор (консервативный и затухающий)

**Код (консервативный):**

```julia
function osc!(du, u, p, t)
    x, v = u
    w = p
    du[1] = v
    du[2] = -w^2 * x
end
u0 = [1.0, 0.0]
w = 1.0
tspan = (0.0, 50.0)
prob = ODEProblem(osc!, u0, tspan, w)
sol = solve(prob)
# plot(sol, vars=(1,2), title="Фазовый портрет: консервативный осциллятор")
```

**Код (затухающий):**

```julia
function damped_osc!(du, u, p, t)
    x, v = u
    w, γ = p
    du[1] = v
    du[2] = -2 * γ * v - w^2 * x
end
u0 = [1.0, 0.0]
w = 1.0; γ = 0.1
tspan = (0.0, 50.0)
prob = ODEProblem(damped_osc!, u0, tspan, (w, γ))
sol = solve(prob)
# plot(sol, vars=(1,2), title="Затухающий осциллятор")
```

![Гармонический осциллятор консервативный](image/9.png){ #fig:007 width=70% }

![Гармонический осциллятор затухающий](image/10.png){ #fig:008 width=70% }

## 5. Выводы

* Были реализованы и проанализированы основные модели, перечисленные в задании: модель экспоненциального роста, логистическая модель, SIR, SEIR, Лотка–Вольтерра (непрерывная и дискретная), модель отбора, гармонические осцилляторы.
* Для дискретной модели ЛВ приведены аналитические формулы равновесий и численная демонстрация.

