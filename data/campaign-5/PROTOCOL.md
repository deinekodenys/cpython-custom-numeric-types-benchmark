# Protocol of campaigns 5 and 6 · Протокол кампаній 5 і 6

[English](#english) · [Українська](#українська)

## English

This is the full protocol, version 2. Version 1 was published on 22 December 2026 before the first
run of either campaign (commit `dfa6fe2`), and campaign 6 was measured under it. Version 2 is for
campaign 5 and is published before the first run of that campaign; section 8 lists the changes. The
launch script refuses to start a server until the published text matches the text it carries. The
`protocol_md5` field of the raw data files is the checksum of the version under which the campaign
was measured.

### 1. Purpose and what is already known

Campaign 5 runs on an Intel server and is the main campaign of the article. Campaign 6 runs on an
AMD server, the control platform: it repeats the same measurement on a different processor. Both use
bare metal servers of Amazon EC2.

The authors know the results of campaign 4, made on an AMD A10-8700P laptop (state placement
+21.5 %, limited API slower by about 5 %), and of a test launch on the same laptop on 30 September
2026 (+23.5 % and −4.6 %), which was made to check changes in the code and is not published. The
directions predicted below agree with those results, so campaigns 5 and 6 test whether the
directions carry over to other processors.

On 22 December 2026, before version 1 of this protocol was published, the launch script was
rehearsed twice on virtual servers of Amazon EC2 (Intel Xeon Platinum 8375C and AMD EPYC 7R32). A
rehearsal includes the smoke test of 6 short runs, so its numbers are known as well: state placement
+25.4 % and +22.6 % on Intel, +21.8 % and +18.1 % on AMD, the effect of the API not established in
any of the four. A virtual server has no fixed frequency, and these numbers are not used in the
analysis. The predictions and the rules of section 4 were written before the rehearsals; since then
only their terms were made uniform, and their content has not changed. Between the rehearsals and
version 1 only `node.sh` and `counters.py` were corrected, which do not take part in the timing.

### 2. Measured cases and run plan

The cases, `measure.py`, `probe.c`, the 18 runs, the Williams design, the empty-loop correction and
the pinning are those of campaign 4. `runner.py` runs unchanged; `campaign.py` starts it and records
the state of the core before and after every run, never during one.

Smoke test (6 short runs), pilot (6 pinned and 6 unpinned runs) and campaign (18 runs) follow each
other without confirmation. The pilot is descriptive and does not decide whether the campaign is run.

### 3. Servers and build

The first type of the list that the account can start in the region is used:

- campaign 5, Intel: `m5zn.metal`, `c7i.metal-24xl`, `c5n.metal`, `c5.metal`;
- campaign 6, AMD: `m8azn.metal-12xl`, `c8a.metal-24xl`, `m8a.metal-24xl`, `c6a.metal`.

CPython 3.12.11 (`--enable-optimizations --with-lto`) and both extension modules are built once, on
a separate server. Both campaigns run the same binary files, so they differ in the hardware only.

### 4. Analysis rules

1. The unit of analysis is the run. Ratios and contrasts are computed within a run.
2. The effects of state placement and of the choice of API, called the level of intervention in
   campaign 4, and their interaction are defined as in rule 3 of campaign 4: means of ln(t5/t3) and
   ln(t7/t4), means of ln(t3/t4) and ln(t5/t7), and the difference ln(t5/t3) − ln(t7/t4).
3. Intervals are 95 % percentile bootstrap intervals of the median, 20 000 resamples, seed 20260824.
4. Predictions, judged separately on each platform:
   - **P1.** The external table is more expensive: the effect of state placement is positive.
   - **P2.** The limited API is more expensive: the effect of the API is negative.
   - **P3.** The class written in Python is more expensive than the slowest of the four C cases of
     the same run.
   - **P4.** Costs add up: t7 / (t4 + t5 − t3) − 1 lies within ±3 %.
5. P1, P2 and P3 are confirmed when the interval excludes zero and the sign is as predicted, refuted
   when it excludes zero with the opposite sign, and not established otherwise. P4 is confirmed when
   the whole interval lies inside ±3 %, refuted when the whole interval lies outside, and not
   established otherwise.
6. An effect is given as a single value only if the interval of the interaction includes zero.
7. Outliers are not removed. A run is excluded only if pinning failed or the one-minute load average
   changed by more than one during the run.
8. Data of different platforms are never pooled. The results of both campaigns are published
   whatever they are, and a disagreement between the platforms is reported in the article.
9. `confirmatory.py` implements these rules. Hardware counters, frequency logs, `post_hoc.py`,
   `multiplicity_ci.py` and `additivity_check.py` are exploratory and do not change the verdicts.

### 5. Conditions

Core 2; SMT off; frequency boost off; `performance` governor; the highest frequency without boost
that the core holds within 1 % under load, measured from the APERF and MPERF counters; interrupts on
CPU 0; NMI watchdog and NUMA balancing off; background services stopped; address space randomisation
on; `PYTHONHASHSEED=0`. Every condition is checked after it is set.

If the server is not bare metal, core 2 is unavailable or no fixed frequency is held, the server is
released before anything is measured. Any other failed condition is reported with the results and
does not cancel the campaign.

### 6. Repetition

Each campaign is run once. A new attempt is allowed only if the previous one ended before
`campaign.json` was written. All attempts are kept and reported.

### 7. Code

SHA-256 of the files that take part in the measurement and the analysis:

```text
7359601cdb53596236f254eae6138e9abbba12ec3a78c4d8cebebe6f007ca99d  measure.py
6888d3c29cc8996ef9ee483ea86b4bc845a4484bd0dd0263da565643d50b6ced  probe.c
f3c7b25c1fcf6dc34e138d60c9546f97638ab46235991e35456b715da765586a  runner.py
dc2e7aa665b5527667250006cad7f6b643ed29dc0b2e1a4b2f922e38a7eea646  run_campaign.sh
b3b2080449f25eef79233289df09fc4f8c17439223493f8049db67f833283414  node.sh
580d272559027b87f7537534c13109ea03a7d0ca65fbe3ab82850478a9a8e93a  collect.sh
d47e9ee63e30b6e2ef4809b0c0010bea565ceff6efb59bcc16b9b7252548ef07  hw.py
3a50e4eb3aaa83f3aaffecdfae8e5177060ddcbecffb253844f8faa14aa96996  prepare_server.py
83d657b5b981163519ca96dd524e4488d57bd0de1834b5d1094fb79dd1b21dfd  campaign.py
cefad84e4deec06434701863d8345a067988ddc635066945b39623946ea78f01  confirmatory.py
e5225c128252354578d0aba52f1d93b038fcac10ab1c02bca1f40e64a09ab820  post_hoc.py
f63f225e1ea83a7f58ad645666ebc309d51ec39b89dd38a0f1a3b7f764d6305b  multiplicity_ci.py
456314602a1cd29f118f41ee87da84b969b8ce7786f2871d06105a1815b404c9  additivity_check.py
89bed6b61248f3b91c59c408eafa6de61d2a6315335e6fd348010880fb586e12  counters.py
```

### 8. Changes

**Version 2, written on 22 December 2026.** Attempt 1 of campaign 5 (`c7i.metal-24xl`) ended while
the server was being prepared, and nothing was measured. The core held 2399.99 MHz at a limit of
2400 MHz. The Linux kernel applies a new limit with a short delay, `prepare_server.py` read the
limits back too early and reported that no fixed frequency was held. It now reads them again until
they appear, for up to 5 seconds. Its checksum in section 7 is new, the other 13 are those of
version 1. The cases, the run plan, the predictions, the rules of section 4 and the conditions of
section 5 have not changed.

The same command completed campaign 6 under version 1: on its server the limits appeared in time.
Its results had not been opened when version 2 was written. Campaign 6 is not repeated (section 6),
and the launch script, which does not take part in the measurement, now compares the protocol only
for a campaign that is still to be run.

## Українська

Це повний протокол, друга редакція. Першу редакцію опубліковано 22 грудня 2026 року, до першого
прогону обох кампаній (коміт `dfa6fe2`), і за нею виміряно кампанію 6. Друга редакція призначена для
кампанії 5 й опублікована до першого прогону цієї кампанії; зміни наведено в розділі 8. Скрипт
запуску не запускає серверів, доки опублікований текст не збігається з тим, який він несе. Поле
`protocol_md5` у файлах первинних даних є контрольною сумою тієї редакції, за якою виміряно
кампанію.

### 1. Мета і що вже відомо

Кампанія 5 виконується на сервері Intel і є основною кампанією статті. Кампанія 6 виконується на
сервері AMD, тобто на контрольній платформі: вона повторює те саме вимірювання на іншому процесорі.
Обидві використовують фізичні сервери Amazon EC2.

Авторам відомі результати кампанії 4 на ноутбуці з AMD A10-8700P (розміщення стану +21,5 %,
обмежений API повільніший приблизно на 5 %) і тестового запуску на тому самому ноутбуці 30 вересня
2026 року (+23,5 % і −4,6 %), який зроблено для перевірки змін у коді й не опубліковано.
Прогнозовані нижче напрями збігаються з цими результатами, тому кампанії 5 і 6 перевіряють, чи
зберігаються напрями на інших процесорах.

22 грудня 2026 року, до публікації першої редакції цього протоколу, скрипт запуску двічі випробувано
на віртуальних серверах Amazon EC2 (Intel Xeon Platinum 8375C і AMD EPYC 7R32). Кожне випробування
містить пробний запуск (smoke test) із 6 коротких прогонів, тому його числа теж відомі: розміщення
стану +25,4 % і +22,6 % на Intel, +21,8 % і +18,1 % на AMD, ефект вибору API в жодному з чотирьох
запусків не встановлено. Віртуальний сервер не має фіксованої частоти, і ці числа в аналізі не
використовуються. Прогнози і правила розділу 4 написано до випробувань, відтоді в них узгоджено лише
терміни, а зміст не змінювався. Після випробувань, до першої редакції, виправлено лише `node.sh` і
`counters.py`, які не беруть участі у вимірюванні часу.

### 2. Випадки і план прогонів

Випадки, `measure.py`, `probe.c`, 18 прогонів, план Вільямса, поправка на порожній цикл і привʼязка
до ядра ті самі, що в кампанії 4. `runner.py` працює без змін; `campaign.py` запускає його і записує
стан вимірювального ядра до і після кожного прогону, але не під час нього.

Пробний запуск (6 коротких прогонів), пілотне дослідження (6 прогонів із привʼязкою і 6 без неї) і
кампанія (18 прогонів) ідуть одне за одним без підтвердження. Пілотне дослідження є описовим і не
вирішує, чи виконувати кампанію.

### 3. Сервери і збірка

Береться перший тип зі списку, який обліковий запис може запустити в регіоні:

- кампанія 5, Intel: `m5zn.metal`, `c7i.metal-24xl`, `c5n.metal`, `c5.metal`;
- кампанія 6, AMD: `m8azn.metal-12xl`, `c8a.metal-24xl`, `m8a.metal-24xl`, `c6a.metal`.

CPython 3.12.11 (`--enable-optimizations --with-lto`) і обидва модулі розширення збираються один раз
на окремому сервері. Обидві кампанії виконують ті самі двійкові файли, тож різниться лише обладнання.

### 4. Правила аналізу

1. Одиницею аналізу є прогін. Усі відношення і різниці обчислюються всередині прогону.
2. Ефекти розміщення стану та вибору API, який у кампанії 4 зветься рівнем втручання, і їхню
   взаємодію визначено як у правилі 3 кампанії 4: середні ln(t5/t3) і ln(t7/t4), середні ln(t3/t4) і
   ln(t5/t7), різниця ln(t5/t3) − ln(t7/t4).
3. Інтервали є перцентильними бутстреп-інтервалами медіани на рівні 95 %, 20 000 повторних вибірок,
   зерно 20260824.
4. Прогнози, вердикт щодо яких виноситься окремо на кожній платформі:
   - **P1.** Зовнішня таблиця дорожча: ефект розміщення стану додатний.
   - **P2.** Обмежений API дорожчий: ефект вибору API відʼємний.
   - **P3.** Реалізація Python дорожча за найповільнішу з чотирьох реалізацій на C того самого
     прогону.
   - **P4.** Адитивність зберігається: t7 / (t4 + t5 − t3) − 1 лежить у межах ±3 %.
5. P1, P2 і P3 підтверджено, якщо інтервал не містить нуля і знак прогнозований, спростовано, якщо
   інтервал не містить нуля, а знак протилежний, інакше не встановлено. P4 підтверджено, якщо весь
   інтервал лежить усередині ±3 %, спростовано, якщо весь інтервал лежить поза цими межами, інакше
   не встановлено.
6. Ефект подається одним числом, лише якщо інтервал взаємодії містить нуль.
7. Викиди не вилучаються. Прогін вилучається лише тоді, коли не вдалася привʼязка до ядра або
   середнє навантаження системи за хвилину змінилося за час прогону більш ніж на одиницю.
8. Дані різних платформ ніколи не зводяться. Результати обох кампаній публікуються, хоч якими вони
   будуть, а розбіжність між платформами зазначається у статті.
9. Ці правила реалізує `confirmatory.py`. Апаратні лічильники, журнали частоти, `post_hoc.py`,
   `multiplicity_ci.py` і `additivity_check.py` є додатковими і вердиктів не змінюють.

### 5. Умови

Вимірювальне ядро 2; одночасну багатопотоковість (SMT) вимкнено; прискорення частоти вимкнено;
регулятор частоти `performance`; найвища частота без прискорення, яку ядро тримає під навантаженням
у межах 1 % за лічильниками APERF і MPERF; переривання на ядрі 0; сторожовий таймер NMI і
балансування NUMA вимкнено; фонові служби зупинено; рандомізація адресного простору ввімкнена;
`PYTHONHASHSEED=0`. Кожну умову перевірено після встановлення.

Якщо сервер не є фізичним, ядро 2 недоступне або фіксована частота не тримається, сервер
звільняється до будь-якого вимірювання. Інша невиконана умова зазначається разом із результатами і
кампанії не скасовує.

### 6. Повторення

Кожна кампанія виконується один раз. Нова спроба дозволена, лише якщо попередня закінчилася до
запису `campaign.json`. Усі спроби зберігаються і зазначаються.

### 7. Код

SHA-256 файлів, які беруть участь у вимірюванні та аналізі, наведено в розділі 7 англійського тексту.

### 8. Зміни

**Друга редакція, складена 22 грудня 2026 року.** Перша спроба кампанії 5 (`c7i.metal-24xl`)
закінчилася під час підготовки сервера, і нічого не виміряно. Вимірювальне ядро тримало 2399,99 МГц
за межі 2400 МГц. Операційна система застосовує нову межу частоти з невеликою затримкою, а
`prepare_server.py` перечитав межі зарано й повідомив, що фіксована частота не тримається. Тепер він
перечитує їх, доки вони зʼявляться, але не довше ніж 5 секунд. Його контрольна сума в розділі 7
нова, решта 13 ті самі, що в першій редакції. Випадки, план прогонів, прогнози, правила розділу 4 й
умови розділу 5 не змінилися.

Кампанію 6 та сама команда виконала за першою редакцією: на її сервері межі застосувалися вчасно.
Коли складали другу редакцію, результатів кампанії 6 ще не відкривали. Кампанія 6 не повторюється
(розділ 6), а скрипт запуску, який не бере участі у вимірюванні, тепер звіряє протокол лише для
кампанії, яку ще належить виконати.
