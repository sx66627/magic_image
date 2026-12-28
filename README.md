<div align="center">

# ✦ Magic Image

**Создавайте и редактируйте изображения с помощью нейросетей — на своём компьютере**

![Windows x64](https://img.shields.io/badge/Windows-x64-2675BF?style=flat-square&logo=windows&logoColor=white)
![Portable](https://img.shields.io/badge/Portable-без_установки-63C6A7?style=flat-square)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Wails](https://img.shields.io/badge/Wails-desktop-EA4C89?style=flat-square)
![Local](https://img.shields.io/badge/Генерация-локально-8B83D6?style=flat-square)
![Nvidia](https://img.shields.io/badge/Nvidia-only-76B900?style=flat-square)

[Возможности](#возможности) · [Первый запуск](#установка-и-первый-запуск) · [Модели](#где-скачать-модели) · [Подборка для 8 и 16 ГБ](#подборка-для-видеокарт-с-8-и-16-гб)

</div>

---

**Magic Image** — portable-приложение для Windows для локальной генерации и редактирования изображений с помощью нейросетей. Программа использует [stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp), написана на Go и Wails и не требует установки Python или PyTorch.

Генерация выполняется на вашем компьютере: промпты, референсы и результаты не отправляются в облачный сервис. Подключение к интернету понадобится для первоначальной загрузки весов моделей.

<div align="center">
  <img src=".github/screen.png" alt="Интерфейс Magic Image: настройки генерации и область результата" width="100%">
  <br>
  <sub>Рабочее пространство Magic Image</sub>
</div>

---

## Возможности

### Модели и режимы

- **Krea 2 Raw и Turbo** — генерация изображения по текстовому описанию.
- **Krea 2 Raw Edit и Turbo Edit** — редактирование с использованием референсов и совместимой LoRA.
- **Krea Turbo Style Reference** — генерация с опорой на стиль одного или двух изображений.
- **Krea Turbo Identity Edit** — перенос субъекта в новую сцену по одному или двум референсам.
- **FLUX.1 dev** — генерация изображения по текстовому описанию.
- **FLUX.1 Kontext dev** — редактирование изображения по референсу и тексту.
- **MiniMax H3 Image** — генерация по тексту и редактирование с использованием до 16 референсов. Интеграция добавлена, но сквозной запуск с реальными весами в текущей сборке пока не проверен.

### Инструменты

- Выбор размера изображения, числа шагов, CFG, seed, sampler и scheduler.
- Поддержка совместимых LoRA для Krea с настройкой силы.
- Выбор и перетаскивание референсов, изменение их порядка и удаление из списка.
- Сохранение выбранных компонентов отдельно для каждого режима, локальная галерея и просмотр результатов.

> [!NOTE]
> Переключателя готовых текстовых стилей Realistic, Comic, 3D и т. п. в текущей версии нет. Желаемый стиль можно указать в промпте или использовать совместимую LoRA.

## Что нужно для запуска

- Windows x64 и установленный Microsoft Edge WebView2 Runtime.
- Совместимая видеокарта NVIDIA, актуальный драйвер и сборка программы с CUDA runtime. Представленная CUDA-сборка проверялась на RTX 4070 Ti SUPER; совместимость с другими видеокартами зависит от сборки runtime и драйвера.
- Свободное место на диске для выбранных весов, оперативная память и видеопамять. Для больших моделей может потребоваться выгрузка в RAM, что замедляет генерацию.
- Для скачивания отдельных моделей на Hugging Face может потребоваться учётная запись и принятие условий доступа.

> [!IMPORTANT]
> Модели в состав приложения не входят. Их необходимо скачать самостоятельно.

## Установка и первый запуск

1. Распакуйте portable-версию в удобную папку, сохранив её структуру.
2. Скачайте компоненты нужной модели из раздела ниже и поместите их в соответствующие папки.
3. Запустите `Magic Image.exe` и выберите режим модели.
4. Нажмите **«Обновить список»** и укажите diffusion-модель, текстовые энкодеры, VAE и другие необходимые компоненты.
5. Введите промпт, при необходимости добавьте референс и нажмите **«Создать изображение»**. Результаты сохраняются в папку `output`.

**Структура папок**

```text
Magic Image portable/
├── Magic Image.exe
├── runtime/                 # stable-diffusion.cpp и необходимые библиотеки
├── models/
│   ├── diffusion_models/    # основные модели генерации
│   ├── text_encoders/       # текстовые энкодеры, vision projector и connector
│   ├── vae/                 # VAE / AE
│   └── loras/               # LoRA; допускаются вложенные папки
└── output/                  # готовые изображения
```

## Где скачать модели

> [!IMPORTANT]
> Для одного режима нужно скачать **все обязательные компоненты**, а не только файл diffusion-модели. Выбирайте один подходящий файл из вариантов каждого компонента.

### Krea 2

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| Diffusion: Krea 2 Raw / Base | [Оригинальные веса Raw](https://huggingface.co/krea/Krea-2-Raw/tree/main) · [GGUF Base](https://huggingface.co/realrebelai/KREA-2_GGUFs/tree/main/BASE) | `models/diffusion_models/` |
| Diffusion: Krea 2 Turbo | [Оригинальные веса Turbo](https://huggingface.co/krea/Krea-2-Turbo/tree/main) · [GGUF Turbo](https://huggingface.co/realrebelai/KREA-2_GGUFs/tree/main/TURBO) | `models/diffusion_models/` |
| Текстовый энкодер Qwen3-VL 4B | [Comfy-Org/Krea-2](https://huggingface.co/Comfy-Org/Krea-2/tree/main/text_encoders) · [Qwen3-VL 4B GGUF](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF/tree/main) | `models/text_encoders/` |
| VAE | [Qwen Image VAE](https://huggingface.co/Comfy-Org/Krea-2/tree/main/vae) или [Wan 2.1 VAE](https://huggingface.co/Comfy-Org/Wan_2.1_ComfyUI_repackaged/blob/main/split_files/vae/wan_2.1_vae.safetensors) | `models/vae/` |
| Vision projector для режимов с референсом | [Qwen3-VL-4B-Instruct-GGUF](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF/tree/main), файл `mmproj-Qwen3VL-4B-Instruct-F16.gguf` | `models/text_encoders/` |
| LoRA для Style Reference | [Ostris Krea 2 Turbo Style Reference](https://huggingface.co/ostris/krea2_turbo_style_reference) | `models/loras/` |
| LoRA для Identity Edit | [Krea 2 Identity Edit v1.1](https://huggingface.co/conradlocke/krea2-identity-edit/blob/main/krea2_identity_edit_v1_1.safetensors) | `models/loras/` |

Для Raw/Turbo text-to-image LoRA необязательна. Для режимов Krea с референсами в текущей версии приложения необходимо выбрать **vision projector и подходящую LoRA**, даже если vision-компонент уже включён в энкодер. Для Edit/Identity с двумя изображениями первым указывается сцена, вторым — субъект. Одна картинка используется как субъект.

Raw/Base и Turbo отличаются не только названием: для Turbo-режимов используйте Turbo checkpoint и подходящие настройки. Если открыть Raw checkpoint в режиме Turbo, он не станет Turbo-моделью.

### FLUX.1 dev и FLUX.1 Kontext dev

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| FLUX.1 dev diffusion | [GGUF от leejet](https://huggingface.co/leejet/FLUX.1-dev-gguf/tree/main) · [оригинальная модель](https://huggingface.co/black-forest-labs/FLUX.1-dev) | `models/diffusion_models/` |
| FLUX.1 Kontext dev diffusion | [GGUF от QuantStack](https://huggingface.co/QuantStack/FLUX.1-Kontext-dev-GGUF/tree/main) · [оригинальная модель](https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev) | `models/diffusion_models/` |
| CLIP-L и T5-XXL | [flux_text_encoders](https://huggingface.co/comfyanonymous/flux_text_encoders/tree/main): `clip_l.safetensors` и один файл T5-XXL | `models/text_encoders/` |
| FLUX VAE / AE | [ae.safetensors](https://huggingface.co/black-forest-labs/FLUX.1-dev/blob/main/ae.safetensors) | `models/vae/` |

FLUX.1 dev создаёт изображение из текста; FLUX.1 Kontext dev редактирует одно исходное изображение. Для обоих режимов нужны CLIP-L, T5-XXL и FLUX AE. Файлы BNB/NF4 в текущем списке моделей приложения исключаются — используйте совместимые GGUF или другие поддерживаемые веса.

### MiniMax H3 Image

| Компонент | Источник | Куда положить |
| --- | --- | --- |
| Diffusion-модель | [MiniMax H3 Image: safetensors](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/tree/main/diffusion_models) · [GGUF от AtomicChat](https://huggingface.co/AtomicChat/MiniMax-H3-Image-GGUF/tree/main) | `models/diffusion_models/` |
| Текстовый энкодер | [MiniMax H3 Qwen3-VL-32B GGUF](https://huggingface.co/leejet/MiniMax-H3-GGUF/tree/main) или меньший [P-H3 Image text encoder](https://huggingface.co/PrunaAI/P-H3-Image-Comfy/tree/main/text_encoders) | `models/text_encoders/` |
| VAE | [MiniMax H3 Image VAE](https://huggingface.co/Comfy-Org/MiniMax-H3-Image/tree/main/vae) | `models/vae/` |
| Vision projector и text connector | [Qwen3-VL vision](https://huggingface.co/Qwen/Qwen3-VL-4B-Instruct-GGUF/tree/main) · [ClipProj](https://huggingface.co/NicoLab28/ClipProj-MiniMax-H3) — при необходимости для выбранного энкодера | `models/text_encoders/` |

Для MiniMax необходим однофайловый diffusion checkpoint с PDD heads и именно **MiniMax H3 Image VAE**. Видео-VAE MiniMax и VAE модели P-H3 Image не подходят. Меньший энкодер `p-h3-image_text_encoder_int8_convrot.safetensors` уже включает connector; для обычного Qwen3-VL нужен совместимый connector. Для работы с изображениями потребуется vision tower в энкодере или подходящий отдельный projector. Совместимость компонентов и примеры приведены в [документации stable-diffusion.cpp](https://github.com/leejet/stable-diffusion.cpp/blob/master/docs/models/minimax_h3_image.md).

В промпте на изображения можно ссылаться как на `<Picture 1>`, `<Picture 2>` и т. д. в порядке списка. По умолчанию для MiniMax выбраны 6 шагов, Euler и CFG 1. Модель очень требовательна; работоспособность конкретного комплекта и скорость на небольших видеокартах не гарантируются.

## Подборка для видеокарт с 8 и 16 ГБ

Ниже — **стартовые варианты**, а не гарантированные требования к памяти: размер файла на диске не равен пиковому расходу VRAM. На результат влияют разрешение, количество референсов, энкодеры, свободная VRAM, драйвер и версия runtime. Начните с небольшого изображения; при нехватке памяти уменьшите разрешение и, где это доступно, включите выгрузку слоёв в RAM или текстовый энкодер на CPU. Для Krea-режимов с референсом эти переключатели не обязательно управляют исполнением DGL-сценария.

| Видеопамять | Режим и основной файл | Остальные компоненты | Что ожидать |
| --- | --- | --- | --- |
| **8 ГБ** | [FLUX.1 dev `flux1-dev-q3_k.gguf`](https://huggingface.co/leejet/FLUX.1-dev-gguf/tree/main), около 5,35 ГБ на диске | `clip_l.safetensors`, `t5xxl_fp8_e4m3fn.safetensors`, `ae.safetensors` | Разумная отправная точка для text-to-image. Может потребоваться выгрузка в RAM и/или энкодер на CPU. |
| **8 ГБ** | [FLUX.1 Kontext `flux1-kontext-dev-Q3_K_M.gguf`](https://huggingface.co/QuantStack/FLUX.1-Kontext-dev-GGUF/tree/main), около 5,37 ГБ | Те же CLIP-L, T5-XXL FP8 и FLUX AE | Для редактирования одного изображения; референс дополнительно расходует память. |
| **8 ГБ** | [Krea 2 Turbo `Krea-2-Turbo-Q3_K_M.gguf`](https://huggingface.co/realrebelai/KREA-2_GGUFs/tree/main/TURBO), около 5,51 ГБ | Qwen3-VL 4B, Qwen Image VAE; для редактирования дополнительно projector и LoRA | Более тяжёлый комплект. Начните с text-to-image и небольшого разрешения; может потребоваться много RAM. |
| **16 ГБ** | [FLUX.1 dev `flux1-dev-q4_k.gguf`](https://huggingface.co/leejet/FLUX.1-dev-gguf/tree/main), около 6,93 ГБ | CLIP-L, T5-XXL FP8 и FLUX AE | Хорошая стартовая точка; при достаточном запасе памяти можно попробовать Q8. |
| **16 ГБ** | [FLUX.1 Kontext `flux1-kontext-dev-Q4_K_M.gguf`](https://huggingface.co/QuantStack/FLUX.1-Kontext-dev-GGUF/tree/main), около 6,93 ГБ | CLIP-L, T5-XXL FP8 и FLUX AE | Для редактирования; требования растут с разрешением. |
| **16 ГБ** | [Krea 2 Turbo `Krea-2-Turbo-Q4_K_M.gguf`](https://huggingface.co/realrebelai/KREA-2_GGUFs/tree/main/TURBO) или [Krea 2 Base `Krea-2-Base-Q4_K_M.gguf`](https://huggingface.co/realrebelai/KREA-2_GGUFs/tree/main/BASE), около 7,2 ГБ | Например, `qwen3vl_4b_int8_convrot.safetensors` и Qwen Image VAE; для референсов также projector и LoRA | Turbo обычно требует меньше шагов; при нехватке памяти используйте выгрузку там, где она поддерживается. |
| **16 ГБ** | [MiniMax H3 Image `MiniMax-H3-Image-AD-Q4_K.gguf`](https://huggingface.co/AtomicChat/MiniMax-H3-Image-GGUF/tree/main), около 11,6 ГБ | P-H3 Image INT8 text encoder, MiniMax H3 Image VAE; для редактирования также совместимый vision | Экспериментальный вариант: модель и компоненты могут не поместиться в VRAM одновременно. Потребуется выгрузка в RAM и много оперативной памяти; возможна очень медленная работа или ошибка нехватки памяти. В приложении комплект ещё не проверен. |

На 8 ГБ MiniMax H3 Image также можно исследовать с более сильной квантизацией и выгрузкой, но такой запуск не является проверенной или рекомендуемой стартовой конфигурацией. Q3 и Q4 уменьшают размер весов ценой возможной потери качества по сравнению с менее сжатыми вариантами.

## Лицензии моделей

У каждой модели, LoRA и отдельно распространяемого компонента свои условия использования. Например, для FLUX.1 dev и Kontext dev действуют условия лицензии **FLUX.1 dev Non-Commercial**; у Krea 2 и MiniMax H3 Image — собственные community-лицензии. Перед скачиванием, распространением или коммерческим использованием проверьте актуальные лицензии на страницах соответствующих авторов.
