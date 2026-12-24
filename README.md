# BOTW JobQueue Yield Patch v2

[English](#lang-en) · [Русский](#lang-ru)

<a name="lang-en"></a>

## English

An opt-in MacNativeGames runtime patch for **Breath of the Wild 1.6.0 on Apple silicon Macs**. It reduces long frames caused by contention on the game's JobQueue lock. In a short 720p test on an M1, v2 cut the worst frame from **54.34 ms to 28.19 ms** compared with v1.

### What changed

When a thread repeatedly fails to acquire the JobQueue lock, v1 lets it use MacNativeGames' existing spin-wait path to yield its virtual core. V2 restarts the existing 50 µs spin-wait budget after each handoff for this lock, spacing out repeated handoffs under contention. The successful lock-acquisition path stays outside the yield logic.

### Apply and enable

You need an existing MacNativeGames BOTW 1.6.0 app, an Apple silicon Mac running macOS 26 or later, Git, Python 3.14, and Xcode developer tools with the macOS 26 SDK or later. This diff targets MacNativeGames commit [`2a0dc186`](https://github.com/ly05010419/MacNativeGames/commit/2a0dc186cf7b80399fd2af6667c94d621b34e75c).

1. Quit BOTW. Back up the app before replacing its runtime. Keep a backup of your profile from `~/Library/Application Support/MacNativeGames/BotW/profile`.
2. Download [`botw-1.6.0-job-queue-yield-v2.patch`](botw-1.6.0-job-queue-yield-v2.patch). Run the following from the directory containing the patch. Apply v2 directly to the pinned source checkout.

   ```sh
   git clone https://github.com/ly05010419/MacNativeGames.git
   cd MacNativeGames
   git switch --detach 2a0dc186cf7b80399fd2af6667c94d621b34e75c
   git apply --check ../botw-1.6.0-job-queue-yield-v2.patch
   git apply ../botw-1.6.0-job-queue-yield-v2.patch
   ```

3. Use the updater from that patched checkout to rebuild the runtime for your existing app. Adjust the app path if needed. If the updater cannot locate the original build directory, pass its path with `--work`.

   ```sh
   app="/Applications/Breath of the Wild.app"
   python3.14 update_runtime.py "$app" --plan
   python3.14 update_runtime.py "$app"
   ```

   Review the plan before running the update. If it reports that your app needs a full rebuild, use a BOTW 1.6.0 app compatible with the pinned checkout. See the [runtime updater at the pinned commit](https://github.com/ly05010419/MacNativeGames/blob/2a0dc186cf7b80399fd2af6667c94d621b34e75c/update_runtime.py).

4. With the app closed, launch it with the flag enabled. The flag applies to this launch.

   ```sh
   open --env MNG_BOTW160_JOB_POLL_YIELD=1 "$app"
   ```

   To confirm activation, look for `[botw] 1.6.0 JobQueue spin retries yield to waiting threads` in `~/Library/Logs/MacNativeGames/botw.log`. To play with the patch disabled, quit and launch from Finder as usual.

### Benchmark

One instrumented session on a **13-inch MacBook Pro (M1, 16 GB)** at **1280×720 with a 60 FPS cap**. Both variants used the same loaded save and the same scripted left/right camera turns while Link stood still. Four windows ran in **v1 → v2 → v2 → v1** order. The table pools the two windows per variant. Average FPS is calculated from mean frame time.

| Metric | v1, yield on contention | v2, yield with a renewed budget |
| --- | ---: | ---: |
| Frames sampled | 1,375 | 1,404 |
| Average FPS | 58.39 | 59.74 |
| 99th-percentile frame time | 25.67 ms | 21.90 ms |
| Longest frame | 54.34 ms | 28.19 ms |
| Frames at or above 25 ms | 19 | 1 |
| Frames at or above 50 ms | 2 | 0 |

This comparison measures the change from v1 to v2 in one scene. A 60 FPS frame budget is 16.67 ms, and some frames still exceeded it with v2. Results across other areas, hardware, and unpatched MacNativeGames remain unmeasured.

### License

MIT. See [LICENSE](LICENSE) for the original MacNativeGames copyright and license notice. This repository distributes the source diff only.

[Читать по-русски](#lang-ru)

<a name="lang-ru"></a>

## Русский

Патч для рантайма MacNativeGames, который можно включить для **Breath of the Wild 1.6.0 на Mac с Apple silicon**. Он уменьшает число долгих кадров, возникающих, когда несколько потоков пытаются захватить блокировку очереди задач JobQueue. В коротком тесте на M1 при 720p самый долгий кадр сократился с **54,34 мс на v1 до 28,19 мс на v2**.

### Что изменилось

Когда потоку несколько раз подряд не удаётся захватить блокировку JobQueue, v1 позволяет ему уступить виртуальное ядро через существующий в MacNativeGames механизм активного ожидания. V2 после каждой передачи ядра заново отсчитывает существующий интервал в 50 мкс для этой блокировки, поэтому при повторных попытках ядро передаётся реже. При успешном захвате блокировки этот механизм не вызывается.

### Как применить и включить патч

Понадобятся готовое приложение BOTW 1.6.0, собранное через MacNativeGames, Mac с Apple silicon и macOS 26 или новее, Git, Python 3.14 и инструменты разработчика Xcode с SDK macOS 26 или новее. Патч рассчитан на коммит MacNativeGames [`2a0dc186`](https://github.com/ly05010419/MacNativeGames/commit/2a0dc186cf7b80399fd2af6667c94d621b34e75c).

1. Закрой BOTW. Перед заменой рантайма сделай резервную копию приложения и профиля из `~/Library/Application Support/MacNativeGames/BotW/profile`.
2. Скачай [`botw-1.6.0-job-queue-yield-v2.patch`](botw-1.6.0-job-queue-yield-v2.patch) и выполни команды из папки с этим файлом. Версия v2 применяется прямо к указанному коммиту.

   ```sh
   git clone https://github.com/ly05010419/MacNativeGames.git
   cd MacNativeGames
   git switch --detach 2a0dc186cf7b80399fd2af6667c94d621b34e75c
   git apply --check ../botw-1.6.0-job-queue-yield-v2.patch
   git apply ../botw-1.6.0-job-queue-yield-v2.patch
   ```

3. Пересобери рантайм для установленного приложения с помощью скрипта обновления из этой копии исходников. При необходимости подставь путь к своему приложению. Если скрипт не находит исходную папку сборки, укажи её через `--work`.

   ```sh
   app="/Applications/Breath of the Wild.app"
   python3.14 update_runtime.py "$app" --plan
   python3.14 update_runtime.py "$app"
   ```

   Перед обновлением проверь вывод команды с `--plan`. Если скрипт сообщает, что нужна полная пересборка, используй приложение BOTW 1.6.0, совместимое с указанным коммитом. [Скрипт обновления в этом коммите](https://github.com/ly05010419/MacNativeGames/blob/2a0dc186cf7b80399fd2af6667c94d621b34e75c/update_runtime.py)

4. Когда приложение закрыто, запусти его с флагом. Он действует на один запуск.

   ```sh
   open --env MNG_BOTW160_JOB_POLL_YIELD=1 "$app"
   ```

   Чтобы проверить, что патч включился, найди строку `[botw] 1.6.0 JobQueue spin retries yield to waiting threads` в журнале `~/Library/Logs/MacNativeGames/botw.log`. Чтобы сыграть с отключённым патчем, закрой приложение и снова открой его через Finder.

### Результаты замеров

Один сеанс замеров на **13-дюймовом MacBook Pro (M1, 16 ГБ)** при **1280×720 с лимитом 60 FPS**. Обе версии тестировались с одним сохранением. Скрипт одинаково поворачивал камеру влево и вправо, пока Линк стоял на месте. Четыре отрезка прошли в порядке **v1 → v2 → v2 → v1**. В таблице объединены оба отрезка для каждой версии. Средний FPS рассчитан по среднему времени кадра.

| Показатель | v1, передача ядра при ожидании | v2, новый отсчёт после каждой передачи |
| --- | ---: | ---: |
| Кадров в выборке | 1 375 | 1 404 |
| Средний FPS | 58,39 | 59,74 |
| 99-й перцентиль времени кадра | 25,67 мс | 21,90 мс |
| Самый долгий кадр | 54,34 мс | 28,19 мс |
| Кадров длительностью от 25 мс | 19 | 1 |
| Кадров длительностью от 50 мс | 2 | 0 |

Замер сравнивает v1 и v2 в одной сцене. При 60 FPS на кадр приходится 16,67 мс, и некоторые кадры на v2 всё ещё превышали это время. Другие локации, устройства и MacNativeGames без патча в этом тесте не замерялись.

### Лицензия

MIT. Исходный текст лицензии и уведомление об авторских правах MacNativeGames находятся в файле [LICENSE](LICENSE). В репозитории публикуется только патч к исходному коду.

[Read in English](#lang-en)
