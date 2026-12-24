# BOTW JobQueue Yield Patch v3

[English](#lang-en) · [Русский](#lang-ru)

<a name="lang-en"></a>

## English

An opt-in MacNativeGames runtime patch for **Breath of the Wild 1.6.0 on Apple silicon Macs**. It targets long frames caused by contention on the game's JobQueue lock.

### What changed

V3 checks the wait queue under the scheduler lock. A spinning JobQueue thread hands off its virtual core only if a waiter can run on that core. The scheduler grants the core and reacquires one through its existing paths. V3 keeps the 50 µs retry budget and batches the diagnostic counter per thread. The successful lock-acquisition path stays outside the yield logic.

### Apply and enable

You need an existing MacNativeGames BOTW 1.6.0 app, an Apple silicon Mac running macOS 26 or later, Git, Python 3.14, and Xcode developer tools with the macOS 26 SDK or later. This diff targets MacNativeGames commit [`2a0dc186`](https://github.com/ly05010419/MacNativeGames/commit/2a0dc186cf7b80399fd2af6667c94d621b34e75c).

1. Quit BOTW. Back up the app before replacing its runtime. Keep a backup of your profile from `~/Library/Application Support/MacNativeGames/BotW/profile`.
2. Download [`botw-1.6.0-job-queue-yield-v3.patch`](botw-1.6.0-job-queue-yield-v3.patch). Run the following from the directory containing the patch. Apply v3 to a clean checkout of this commit.

   ```sh
   git clone https://github.com/ly05010419/MacNativeGames.git
   cd MacNativeGames
   git switch --detach 2a0dc186cf7b80399fd2af6667c94d621b34e75c
   git apply --check ../botw-1.6.0-job-queue-yield-v3.patch
   git apply ../botw-1.6.0-job-queue-yield-v3.patch
   ```

3. Use the updater from that patched checkout to rebuild the runtime for your existing app. Adjust the app path if needed. If the updater cannot locate the original build directory, pass its path with `--work`.

   ```sh
   app="/Applications/Breath of the Wild.app"
   python3.14 update_runtime.py "$app" --plan
   python3.14 update_runtime.py "$app"
   ```

   Run the second command after the plan reports `express`. If it reports that your app needs a full rebuild, use a BOTW 1.6.0 app compatible with the pinned checkout. See the [runtime updater at the pinned commit](https://github.com/ly05010419/MacNativeGames/blob/2a0dc186cf7b80399fd2af6667c94d621b34e75c/update_runtime.py).

4. With the app closed, launch it with the flag enabled. The flag applies to this launch.

   ```sh
   open --env MNG_BOTW160_JOB_POLL_YIELD=1 "$app"
   ```

   To confirm activation, look for `[botw] 1.6.0 JobQueue spin retries yield to waiting threads (v3)` in `~/Library/Logs/MacNativeGames/botw.log`. To play with the patch disabled, quit and launch from Finder as usual.

### 60 Hz pacing profile

Set **Resolution** to **720p**, **Frame lock** to **60 fps**, and **Frame interpolation (MetalFX)** to **Off**. Quit the app, then start it with both options enabled.

```sh
app="/Applications/Breath of the Wild.app"
open --env MNG_BOTW160_JOB_POLL_YIELD=1 --env DM_PRESENT_LINK=0 "$app"
```

`DM_PRESENT_LINK=0` selects MacNativeGames’ existing clock and FIFO presentation path. Metal’s vertical sync stays enabled. Both options apply to this launch. The profile was tested on a fixed 60 Hz display.

### Recorded gameplay benchmark

The test used a 13-inch MacBook Pro with an M1 and 16 GB of RAM at 1280×720, with a 60 FPS cap on the built-in 60 Hz display. Each run replayed the same recorded controller inputs, including running and button presses, from a fresh copy of the same save. Each measured window covered 2,337 game frames. Replay holds the input sequence fixed. Game state and timing can still vary between runs.

The target was **16.67 ±5 ms per displayed frame**. Intervals come from successive Metal `presentedTime` timestamps in the measured window. If a game frame is dropped before display, the measured interval spans the gap between the frames that were shown. Displayed FPS is the inverse of the mean of those intervals.

| Runtime and pacing mode | Runs | Intervals outside ±5 ms | Within ±5 ms | Displayed FPS | Longest interval |
| --- | ---: | ---: | ---: | ---: | ---: |
| Original runtime from the pre-patch backup | 1 | 83 / 2,290 | 96.38% | 57.85 | 50.00 ms |
| V2, default pacing | 2 | 110 / 4,609 | 97.61% | 58.60 | 33.33 ms |
| V3, default pacing | 1 | 57 / 2,300 | 97.52% | 58.53 | 50.00 ms |
| V2, game clock | 1 | 26 / 2,336 | 98.89% | 59.34 | 33.33 ms |
| V3, game clock | 2 | 52 / 4,672 | 98.89% | 59.33 | 50.00 ms |

With the game clock, V3 produced 24 and 28 out-of-range intervals in its two replays. The game clock accounted for the measurable improvement in display cadence. With the same pacing mode, the replays showed similar results for V2 and V3. A strict ±5 ms bound for every interval was outside the measured result.

### 720p with MetalFX upscaling

To use the tested upscaling preset, select **Resolution → 720p + MetalFX**, keep the 60 FPS cap and frame interpolation off, and launch with the same two flags. On the test Mac, the preset upscaled 1280×720 to 2956×1848.

| V3 with game clock | Runs | Intervals outside ±5 ms | Within ±5 ms | Displayed FPS | Longest interval |
| --- | ---: | ---: | ---: | ---: | ---: |
| 720p | 3 | 80 / 7,008 | 98.86% | 59.32 | 50.00 ms |
| 720p + MetalFX upscaling | 2 | 83 / 4,672 | 98.22% | 58.93 | 50.00 ms |

This comparison includes one additional 720p run from the MetalFX test session. Plain 720p stayed closer to the 60 Hz target on this Mac.

### License

MIT. See [LICENSE](LICENSE) for the original MacNativeGames copyright and license notice. This repository distributes the source diff only.

[Читать по-русски](#lang-ru)

<a name="lang-ru"></a>

## Русский

Патч для рантайма MacNativeGames, который можно включить для **Breath of the Wild 1.6.0 на Mac с Apple silicon**. Он предназначен для уменьшения числа долгих кадров, которые возникают, когда несколько потоков пытаются захватить блокировку очереди задач JobQueue.

### Что изменилось

V3 проверяет очередь ожидания под блокировкой планировщика. Поток, занятый ожиданием JobQueue, уступает ядро, когда в очереди есть поток с допуском к этому ядру. Передача и повторный захват идут через существующий планировщик. Интервал в 50 мкс сохранён, а обновления диагностического счётчика теперь группируются по потокам. Путь успешного захвата блокировки проходит без вызова планировщика.

### Как применить и включить патч

Понадобятся готовое приложение BOTW 1.6.0, собранное через MacNativeGames, Mac с Apple silicon и macOS 26 или новее, Git, Python 3.14 и инструменты разработчика Xcode с SDK macOS 26 или новее. Патч рассчитан на коммит MacNativeGames [`2a0dc186`](https://github.com/ly05010419/MacNativeGames/commit/2a0dc186cf7b80399fd2af6667c94d621b34e75c).

1. Закрой BOTW. Перед заменой рантайма сделай резервную копию приложения и профиля из `~/Library/Application Support/MacNativeGames/BotW/profile`.
2. Скачай [`botw-1.6.0-job-queue-yield-v3.patch`](botw-1.6.0-job-queue-yield-v3.patch) и выполни команды из папки с этим файлом. Примени v3 к чистой копии этого коммита.

   ```sh
   git clone https://github.com/ly05010419/MacNativeGames.git
   cd MacNativeGames
   git switch --detach 2a0dc186cf7b80399fd2af6667c94d621b34e75c
   git apply --check ../botw-1.6.0-job-queue-yield-v3.patch
   git apply ../botw-1.6.0-job-queue-yield-v3.patch
   ```

3. Пересобери рантайм для установленного приложения с помощью скрипта обновления из этой копии исходников. При необходимости подставь путь к своему приложению. Если скрипт не находит исходную папку сборки, укажи её через `--work`.

   ```sh
   app="/Applications/Breath of the Wild.app"
   python3.14 update_runtime.py "$app" --plan
   python3.14 update_runtime.py "$app"
   ```

   Выполни вторую команду, если план показывает `express`. Если скрипт сообщает, что нужна полная пересборка, используй приложение BOTW 1.6.0, совместимое с указанным коммитом. [Скрипт обновления в этом коммите](https://github.com/ly05010419/MacNativeGames/blob/2a0dc186cf7b80399fd2af6667c94d621b34e75c/update_runtime.py)

4. Когда приложение закрыто, запусти его с флагом. Он действует на один запуск.

   ```sh
   open --env MNG_BOTW160_JOB_POLL_YIELD=1 "$app"
   ```

   Чтобы проверить, что патч включился, найди строку `[botw] 1.6.0 JobQueue spin retries yield to waiting threads (v3)` в журнале `~/Library/Logs/MacNativeGames/botw.log`. Чтобы сыграть с отключённым патчем, закрой приложение и снова открой его через Finder.

### Режим для экрана 60 Гц

Выбери **Resolution → 720p**, **Frame lock → 60 fps** и **Frame interpolation (MetalFX) → Off**. Закрой игру и запусти её с двумя параметрами.

```sh
app="/Applications/Breath of the Wild.app"
open --env MNG_BOTW160_JOB_POLL_YIELD=1 --env DM_PRESENT_LINK=0 "$app"
```

`DM_PRESENT_LINK=0` включает существующий в MacNativeGames таймер игры и вывод кадров в порядке поступления. Вертикальная синхронизация Metal остаётся включённой. Оба параметра действуют на этот запуск. Режим проверен на экране с фиксированной частотой 60 Гц.

### Замеры на записанном маршруте

Тест прошёл на 13-дюймовом MacBook Pro с M1 и 16 ГБ оперативной памяти при 1280×720, лимите 60 FPS и частоте встроенного дисплея 60 Гц. В каждом прогоне воспроизводилась одна запись управления с бегом и нажатиями кнопок, начиная со свежей копии одного сохранения. Каждый замер охватывал 2 337 игровых кадров. Запись повторяет действия игрока. Состояние игры и длительность кадров могут различаться между прогонами.

Целевой интервал показа кадра составлял **16,67 ±5 мс**. Интервалы рассчитаны по соседним отметкам `presentedTime` от Metal. Когда игровой кадр пропущен, измеренный интервал охватывает весь промежуток между фактически показанными кадрами. FPS на экране рассчитан по среднему интервалу показа.

| Рантайм и режим вывода | Прогонов | Интервалов вне ±5 мс | В пределах ±5 мс | FPS на экране | Самый длинный интервал |
| --- | ---: | ---: | ---: | ---: | ---: |
| Исходный рантайм из резервной копии до патча | 1 | 83 / 2 290 | 96,38% | 57,85 | 50,00 мс |
| V2, стандартный вывод | 2 | 110 / 4 609 | 97,61% | 58,60 | 33,33 мс |
| V3, стандартный вывод | 1 | 57 / 2 300 | 97,52% | 58,53 | 50,00 мс |
| V2, таймер игры | 1 | 26 / 2 336 | 98,89% | 59,34 | 33,33 мс |
| V3, таймер игры | 2 | 52 / 4 672 | 98,89% | 59,33 | 50,00 мс |

С таймером игры у V3 было 24 и 28 интервалов вне допуска в двух прогонах. Основной выигрыш в ритме вывода дал таймер игры. При одинаковом режиме вывода V2 и V3 показали близкие результаты. Допуск ±5 мс для каждого кадра остался недостигнутым.

### 720p с масштабированием MetalFX

Для масштабирования выбери **Resolution → 720p + MetalFX**, оставь лимит 60 FPS и выключенную интерполяцию кадров. Запускай игру с теми же двумя параметрами. На тестовом Mac картинка масштабировалась с 1280×720 до 2956×1848.

| V3 с таймером игры | Прогонов | Интервалов вне ±5 мс | В пределах ±5 мс | FPS на экране | Самый длинный интервал |
| --- | ---: | ---: | ---: | ---: | ---: |
| 720p | 3 | 80 / 7 008 | 98,86% | 59,32 | 50,00 мс |
| 720p с масштабированием MetalFX | 2 | 83 / 4 672 | 98,22% | 58,93 | 50,00 мс |

В это сравнение входит ещё один прогон в 720p из той же серии замеров, что и прогоны с MetalFX. На этом Mac обычный режим 720p чаще укладывался в целевой интервал для 60 Гц.

### Лицензия

MIT. Исходный текст лицензии и уведомление об авторских правах MacNativeGames находятся в файле [LICENSE](LICENSE). В репозитории публикуется только патч к исходному коду.

[Read in English](#lang-en)
