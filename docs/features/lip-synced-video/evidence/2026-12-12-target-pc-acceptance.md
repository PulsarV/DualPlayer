# T23 acceptance on the target PC - 2026-12-12 (DRAFT)

> **Чернетка.** Сесія 1 з 4 за [t23-acceptance-run-guide.md](t23-acceptance-run-guide.md) (12.12 вдень + повтор CPU для HEVC і прогін H.264 увечері 12–13.12). Ще попереду: заміри телефоном (сесія 2), L1–L4 і решта розділу 6 (сесія 3), підсумок (сесія 4).

- PC: Dell OptiPlex 7450 AIO, Intel Core i5-7500, Intel HD Graphics 630, один дисплей 1920×1080 @ 60 Гц, Windows 11 Pro (uk-UA)
- Збірка: `master` `fdd45ca`, Release, зібрана на ПК; тести на ПК зелені (Core 648, Media 178/18 skipped, Console 152, App 205, Platform.Windows 41/10 skipped, Platform.MacOS 11/8 skipped), 0 попереджень
- Пристрої: Realtek Audio (дріт), MOTIF II A.N.C. (BT), JBL Tune 520BT (BT)
- Підготовка ПК: сон, гібернацію, вимкнення монітора і заставку вимкнено; Windows Update призупинено на 7 днів; виключення Defender для `D:\DualPlayer`, `D:\DualPlayerTest`, `D:\Video`. Початкові налаштування збережено в `D:\DualPlayerTest\restore\original-settings.json` — відновити після сесії 4
- Запуск: заплановані завдання Windows в інтерактивній сесії, керування через SSH з Mac
- Сирі дані: [./2026-12-12-target-pc-acceptance/](2026-12-12-target-pc-acceptance/)

## Long run — HEVC (2 h)

Файл `Fallen (1998) BDRip 1080p H.265` (HEVC 1080p), 14:11–16:15, `reason end`. Вихід 1 — MOTIF II, доріжка 1 (ukr); вихід 2 — JBL, доріжка 3 (eng). Затримка картинки 200 мс (типові 200 мс для BT-навушників, зміщень ще немає).

| Measure | Threshold | Measured | Verdict |
|---|---|---|---|
| Late + dropped frames | ≤ 1 / min | 0 late, 0 dropped, 0 skipped за 124 хв (124 записи `FrameCounters`) | PASS |
| CPU average (OS counter) | ≤ 15 % | не записано — див. нижче; повтор увечері | NOT MEASURED |
| Picture vs due (`PictureTiming`) | — | 7 451 записів, середнє \|err\| 4.2 мс, max 13.3 мс, > 20 мс: 0 | інформативно |
| Audio drift per output | — | max \|drift\| MOTIF 0.010 мс, JBL 0.018 мс; корекція ≤ 3.7 ppm; underruns 0; device lost 0 | інформативно |
| Played | — | 02:04:11.5 на обох виходах | — |

**CPU не виміряно.** `typeperf` не стартував: на українській Windows назви лічильників локалізовані («No valid counters»), а класи `Win32_PerfFormattedData_*` у WMI відсутні. Замінено на семплер без лічильників продуктивності (`GetSystemTimes` для загального навантаження + `TotalProcessorTime` процесу `DualPlayer`, 1 с); перевірено на ПК. CPU повторено ввечері — див. наступний розділ.

## Long run — HEVC repeat for CPU (2 h)

Той самий файл і збірка, 23:04–01:08, `reason end`. Вихід 1 — MOTIF II, доріжка 3 (eng 5.1, найважче декодування); вихід 2 — JBL, доріжка 2 (ukr). Затримка картинки 200 мс. Служба Transmission зупинена з ~7-ї хвилини на прохання власника (до того брала ~0.08 % CPU).

| Measure | Threshold | Measured | Verdict |
|---|---|---|---|
| CPU — процес `DualPlayer` (разом із libmpv) | ≤ 15 % of total CPU | середнє **6.4 %**, max 32.3 % (1-секундний пік); 10-хвилинні середні 6.1–7.1 % | PASS, якщо поріг — про програвач |
| CPU — увесь ПК (`GetSystemTimes`) | ≤ 15 % of total CPU | середнє **17.0 %**, max 60 %; 10-хвилинні середні 16.6–17.6 % | FAIL, якщо поріг — про весь ПК |
| Late + dropped frames | ≤ 1 / min | 0 late, 0 dropped, 0 skipped за 124 хв | PASS |
| Picture vs due (`PictureTiming`) | — | 7 451 записів, середнє \|err\| 4.3 мс, max 14.0 мс, > 20 мс: 0 | інформативно |
| Audio drift per output | — | MOTIF: −8.2 мс один раз на першій секунді, далі ≈ 0; JBL max 0.015 мс; корекція ≤ 2.9 ppm; underruns 0 | інформативно |
| Start | L1 ≤ 3 s | `CommandToFirstFrame` 6.5 с, `NotLipSynced Command=start AfterCommandMs=7153` | див. Finding 1 |

Розподіл CPU за 15-секундний зріз на 7-й хвилині (4 ядра, % усього CPU): `DualPlayer` 5.4, `audiodg` (аудіорушій Windows, обробляє звук програвача для двох BT-виходів) 3.1, `dwm` (композитор, виводить картинку) 1.6, `System` 0.8, решта < 0.3 кожен; сума видимих процесів 12.2 %. Близько 4.5 % загального навантаження не прив'язані до видимих процесів (переривання/DPC BT і GPU, захищені процеси). Сторонніх «важких» процесів немає.

**Відкрите питання (власник):** spec §6 «≤ 15 % of total CPU» не каже, чиє навантаження міряється — програвача чи всього ПК. Пропозиція: мірою вважати процес `DualPlayer` (6.4 % — PASS), загальне навантаження й внесок `audiodg`/`dwm` (≈ 11 % разом із програвачем) записувати інформативно; після рішення уточнити формулювання spec.

## Long run — H.264 (1.5 h)

Файл `The.Riverman.2004.1080p.BluRay.DD.2.0.x264` (H.264 1080p), 01:30–03:00 13.12, `reason end`. Фільм триває 1 год 30 хв — коротший за 2 год з AC; довшого H.264-фільму на ПК немає. Вихід 1 — MOTIF II, доріжка 1 (ukr, обрана власником після 3-хвилинного прослуховування обох українських доріжок); вихід 2 — JBL, доріжка 3 (eng). Затримка картинки 200 мс. Системні курсори «зайнято» на час прогону приховано (`SetSystemCursor`, без змін у реєстрі; повернуто скриптом після виходу) — обхід Finding 2, на вимірювання не впливає.

| Measure | Threshold | Measured | Verdict |
|---|---|---|---|
| Late + dropped frames | ≤ 1 / min | 0 late, 0 dropped, 0 skipped за 90 хв | PASS (90 хв замість 120) |
| CPU — процес `DualPlayer` | ≤ 15 % of total CPU | середнє **5.9 %**, max 34.5 %; 10-хвилинні середні 5.7–6.2 % | інформативно (поріг — про HEVC) |
| CPU — увесь ПК | — | середнє **15.8 %**; 10-хвилинні середні 15.1–16.3 % | інформативно |
| Picture vs due (`PictureTiming`) | — | 5 420 записів, середнє \|err\| 4.3 мс, max 14.2 мс, > 20 мс: 0 | інформативно |
| Audio drift per output | — | max \|drift\| MOTIF 0.012 мс, JBL 0.013 мс; корекція ≤ 5.9 ppm; underruns 0; device lost 0 | інформативно |
| Start | L1 ≤ 3 s | `CommandToFirstFrame` 6.3 с, `NotLipSynced Command=start AfterCommandMs=6917` | див. Finding 1 |

## Section 6 — automated checks

Звіт: [section6-checks-report.txt](2026-12-12-target-pc-acceptance/section6-checks-report.txt).

| Check | Expected | Observed | Verdict |
|---|---|---|---|
| r1 audio-only file | refused, no window | `video.no_picture`, exit 2 | PASS |
| r2 file without read access | refused, no window | `playback.file_access_denied`, exit 4 | PASS |
| r3 `--screen 9` | refused, no window | `start.screen_not_found`, exit 2, «Connected screens: 1 (1920x1080, main)» | PASS |
| r4 libmpv missing | refused, no window | `mpv.not_found`, exit 2 (dll повернуто) | PASS |
| r5 `play` without file | usage | `cli.usage`, exit 2 | PASS |
| r6 four `--out` | refused | `outputs.too_many`, exit 2 | PASS |
| f1 fullscreen on main screen | full screen, no taskbar | знімок екрана — повністю чорний 1920×1080 без панелі задач, exit 0 | PASS |
| e1 Esc during start | start abandoned, exit 0 | Esc пішов на 10-й с, коли вже грало | INCONCLUSIVE — повторити в сесії 3 |
| t1 damaged file (AC-06b) | `PictureFailed` → end with note | файл, обрізаний до 10 % байтів, закінчився звичайним EOF (`reason end`), `PictureFailed` немає | NOT VERIFIED — потрібен файл, пошкоджений посередині |
| `--screen 2` | opens on 2nd screen | на ПК один дисплей | NOT TESTABLE |

## Findings

1. **Повільний старт / `NotLipSynced` на старті.** `CommandToFirstFrame` 3.45–3.56 с з Realtek і 5.7 с з двома BT-навушниками при бюджеті L1 3 с. Сам рушій швидкий (пристрої стартують за ~0.86 с, перший звук за ~0.99 с від команди сесії); ~2.4 с забирають старт застосунку і передстартові перевірки (probe, відкриття/звільнення пристроїв). Через це кожен старт пише `NotLipSynced Command=start AfterCommandMs=4283…6265 ErrorMs=0` — вікно рахується від запуску процесу. Ймовірний FAIL L1; після приймання — `/sdd:fix`.
2. **Курсор-спінер над картинкою.** Під час відтворення над дочірнім вікном mpv видно курсор «зайнято», він рухається за мишею (спостереження власника). `Cursor="None"` у `PlaybackWindow.axaml` не діє на HWND mpv — суперечить `screens.md` («no cursor»). Після приймання — `/sdd:fix`.
3. **Зовнішнє втручання ~15:00.** Телефон випадково під'єднався до JBL, на слух був лаг. У лозі 14:58–15:02 дрейф JBL ≈ 0, underrun немає — затримка виникла в BT-каналі, рушій її не бачить. На кадри і CPU не впливає. Перед сесією 2 від'єднати телефон від навушників.
4. **Назви пристроїв у перенаправленому stdout** показуються з битим кодуванням (OEM-сторінка). Косметичне.

## Remaining

- Рішення власника: чи достатньо 90-хвилинного H.264-прогону, чи потрібен H.264-фільм ≥ 2 год.
- Рішення власника: чиє навантаження міряє поріг CPU.
- Сесія 2: заміри lip-sync телефоном (AC-16) до і після зміщень.
- Сесія 3: L1–L4, повтор e1, файл, пошкоджений посередині (AC-06b), тека з 5000 файлів.
- Сесія 4: підсумок, вердикт, відновлення налаштувань ПК і прибирання.
