# PyLearn MN/EN — Монгол ба Англи хэлээр Python сурах вэб програм

[🇬🇧 English version below / Англи хувилбар доор бий](#english-version)

**PyLearn MN/EN** нь анхан шатны сурагчдад зориулан **Python 3** хэлийг **Монгол / Англи** хос хэлээр сурах, хөтөч дээрээ шууд код бичиж турших, тестээр мэдлэгээ шалгах боломжтой ганц HTML файлтай интерактив сургалтын програм юм. Нэмэлт програм суулгах эсвэл сервер асаах шаардлагагүй.

---

## Онцлогууд

- **3 хэлний горим:** `🇲🇳 Монгол`, `🇬🇧 English`, болон `🌐 MN + EN` зэрэгцүүлсэн хос хэлний горимоор хүссэн үедээ шилжинэ.
- **Гэгээлэг / Харанхуй горим (Light / Dark Mode):** Харааны ачааллыг багасгах харанхуй горимын товчлууртай. Сонголт хөтөч дээр хадгалагддаг бөгөөд анх нээхэд төхөөрөмжийн тохиргоог дагана.
- **6 анхан шатны хичээл:** Энгийн тайлбар, туршиж болох жишээ код, дадлага даалгавар, санамж болон хариутай.
- **Код турших талбар (Sandbox):** Бодит Python 3 хөдөлгүүр (Skulpt) болон оффлайн орчинд ажиллах Mini-Python нөөц хөдөлгүүртэй.
- **12 асуулттай тест:** Сэдвээр шүүж өгөх боломжтой, шууд тайлбар болон шилдэг онооны бүртгэлтэй.
- **Товч лавлах (Cheat Sheet):** Түгээмэл 12 түлхүүр үг, функц болон нэг товшилтоор Sandbox руу оруулж турших жишээтэй.
- **Ахиц хадгалах:** Дууссан хичээлүүд, шилдэг тестийн оноо, хэл, загвар, сүүлд бичсэн кодыг хөтчийн `localStorage`-д автоматаар хадгална.

---

## Файлын бүтэц

```text
.
├── index.html    # PyLearn MN/EN — бүх HTML, CSS, JavaScript нэг файлд
└── README.md     # Баримт бичиг (Монгол / English)
```

---

## Ашиглах заавар

### 1. Шууд нээх (Хамгийн хялбар)
1. Энэ хавтсыг татаж авах эсвэл хуулж авна.
2. **`index.html`** файл дээр хоёр удаа дарж дурын орчин үеийн хөтчөөр (Chrome, Edge, Firefox, Safari) нээнэ.
3. Дээд хэсэгт байрлах **🇲🇳 Монгол**, **🇬🇧 English**, **🌐 MN + EN** товчнуудаар хэлээ сонгоно.
4. Нар/сарны дүрстэй товчоор **Гэгээлэг / Харанхуй** горимоо солино.

### 2. Локал серверээр ажиллуулах (Сонголттой)
Ангийн дотоод сүлжээгээр хуваалцах бол:

```bash
python3 -m http.server 8000
```

Дараа нь хөтөч дээр `http://localhost:8000/index.html` хаягаар орно.

> **Багш, сурагчдад зориулсан зөвлөгөө:** Бүх програм ганц `index.html` файл тул USB флаш диск, Google Classroom эсвэл чатаар хуваалцахад маш хялбар.

---

## Хичээлийн хөтөлбөр (6 хичээл)

1. **Хэвлэх — `print()`** — Дэлгэц дээр текст, тоо гаргах, хашилт ашиглах, `#` тайлбар бичих.
2. **Хувьсагч ба өгөгдлийн төрөл** — `str` (текст), `int` (бүхэл тоо), `float` (бутархай тоо), `bool` (`True`/`False`).
3. **Тооцоолол ба тэмдэгт мөр** — Арифметик үйлдэл (`+`, `-`, `*`, `/`, `**`) ба `f-string`.
4. **Нөхцөл шалгах (`if / elif / else`)** — Шийдвэр гаргах логик ба 4 хоосон зайн дотогшлуулалт (`indent`).
5. **Давталт (`for` ба `while`)** — `range()` ашиглан тодорхой тоогоор давтах болон нөхцөл үнэн байх үед давтах.
6. **Жагсаалт ба функц** — Дөрвөлжин хаалттай жагсаалт (`[ ]`), `len()` функц, `def`-ээр өөрийн функц үүсгэх.

Хичээл бүр дараах хэсгүүдийг агуулна:
- Тайлбар (Монгол, Англи эсвэл зэрэгцүүлсэн хос хэлээр)
- Жишээ код ба **▶ Туршиж үзэх** товч (шууд Sandbox руу ачаална)
- Дадлага даалгавар (**💡 Санамж харах**, **🔑 Хариу харах**, **→ Хариуг Sandbox дээр турших**)
- **Дууссан гэж тэмдэглэх** товч болон Өмнөх / Дараагийн хичээл шилжих товчнууд

---

## Код турших талбар (Sandbox)

- **Skulpt 1.2.0 хөдөлгүүр:** Python 3 кодыг хөтөч дээр шууд ажиллуулна. `input()` ашиглахад хөтчийн энгийн pop-up биш, тусгай цонх (modal) гарч утга авна.
- **Оффлайн Mini-Python нөөц хөдөлгүүр:** Интернетгүй үед Skulpt ачаалагдахгүй бол суурилуулсан JavaScript хөдөлгүүр автоматаар идэвхжиж `print()`, хувьсагч, тооцоолол, f-string, `if/elif/else`, `for ... in range()` / жагсаалт, `while` (1000 давталтын хамгаалалттай), `len()`, `int()`, `float()`, `str()`, `input()`, энгийн `def` функцуудыг ажиллуулна.
- **5 бэлэн загвар:** *Сайн уу Дэлхий*, *Тооны машин*, *Дүн шалгагч*, *Давталт тоологч*, *Жагсаалтын нийлбэр*.
- **Ойлгомжтой алдааны тайлбар:** `SyntaxError`, `NameError`, `IndentationError`, `TypeError`, `ZeroDivisionError` зэрэг алдааг анхан шатны сурагчдад зориулан Монгол, Англи хэлээр энгийн тайлбарлана.
- **Удирдлагын товчнууд:** **Сэргээх** (Reset), **Цэвэрлэх** (Clear), **Ажиллуулах** (Run), гаралтыг **Цэвэрлэх** (Clear Output).

---

## Тест ба Товч лавлах

### Тест (Quizzes)
- Нийт **12 олон сонголттой асуулт** (хичээл бүрээс 2 асуулт).
- Сэдэв тус бүрээр эсвэл **Бүх сэдэв (12 асуулт)** горимоор өгөх боломжтой.
- Хариулт бүр дээр зөв/бурууг шууд зааж, хос хэлээр тайлбар өгнө.
- Хамгийн өндөр авсан онооны хувийг дээд самбарт хадгалж харуулна.

### Товч лавлах (Cheat Sheet)
- `print()`, `input()`, `int()`, `str()`, `float()`, `if / elif / else`, `for ... in`, `while`, `def`, `list [ ]`, `len()`, `# comment` гэсэн 12 үндсэн ойлголтын Монгол/Англи тайлбар ба жишээ.
- Мөр бүрт байгаа **▶ Турших** товчоор жишээг шууд Sandbox руу оруулж ажиллуулна.

---

## Гарын товчлолууд

| Товчлол | Үйлдэл |
| :--- | :--- |
| `Tab` | Код засварлагчид 4 хоосон зай оруулна |
| `Ctrl+Enter` / `Cmd+Enter` | Python кодыг ажиллуулна |

---

## Хөтөч дээр хадгалагддаг өгөгдөл (`localStorage`)

| Түлхүүр (Key) | Хадгалдаг мэдээлэл |
| :--- | :--- |
| `pylearn_mn_en_state_v1` | Хэлний горим, идэвхтэй таб ба хичээл, дууссан хичээлүүд, шилдэг тестийн оноо, сүүлд бичсэн Sandbox код |
| `pylearn_theme` | `'light'` эсвэл `'dark'` горимын сонголт |

Сургалтын дундын компьютер дээр ахицыг тэглэх бол хөтчийн site data-г цэвэрлэх эсвэл DevTools Console дээр `localStorage.clear()` гэж ажиллуулна.

---

## Гадаад сангууд ба Оффлайн ажиллагаа

- **Tailwind CSS CDN** (`cdn.tailwindcss.com`) — Загвар ба зохиомж.
- **Google Fonts** (`Inter`, `JetBrains Mono`) — Үсгийн фонт.
- **Skulpt 1.2.0** (`cdn.jsdelivr.net`) — Хөтөч дээрх бүрэн Python 3 хөдөлгүүр.

> **Интернетгүй үед:** Tailwind CSS, Google Fonts болон Skulpt ачаалагдахгүй ч суурилуулсан **оффлайн Mini-Python хөдөлгүүр** автоматаар ажиллаж анхан шатны жишээ кодуудыг гүйцэтгэнэ.

---

## Хичээл ба асуулт өөрчлөх (Багш нарт)

`index.html` доторх `<script>` хэсгийн дараах массивуудыг засаж өөрийн хичээл, асуулт нэмэх боломжтой:

- **`LESSONS`** — Хичээл (`id`, `icon`, `titleEn`, `titleMn`, `descEn`, `descMn`, `code`, `challengeEn`, `challengeMn`, `hintEn`, `hintMn`, `solution`).
- **`TEMPLATES`** — Sandbox-ийн бэлэн загварууд.
- **`QUIZ_QUESTIONS`** — Тестийн асуултууд (`topic` талбараар хичээлийн `id`-тай холбогдоно).
- **`CHEAT_SHEET`** — Товч лавлахын түлхүүр үгс ба жишээ.

---

## Онлайн байршуулах санаа

Энэ хавтсыг **GitHub Pages**, **Netlify** эсвэл сургуулийн дотоод сүлжээнд байршуулснаар сурагчид нэг холбоосоор шууд орж суралцах боломжтой.

---
---

<a id="english-version"></a>

# PyLearn MN/EN — Learn Python in Mongolian & English

[🇲🇳 Монгол хувилбар руу буцах / Back to Mongolian](#pylearn-mnen--монгол-ба-англи-хэлээр-python-сурax-вэб-програм)

**PyLearn MN/EN** is an interactive, single-file bilingual (**Mongolian & English**) web application built for beginner students learning **Python 3**. No installation, build step, or backend server is required—just open `index.html` in any modern browser.

---

## Features

- **3 Language Modes:** Switch anytime between `🇲🇳 Монгол`, `🇬🇧 English`, and `🌐 MN + EN` side-by-side mode.
- **Light / Dark Mode:** Accessible theme toggle saved in `localStorage` that respects OS preferences on first load with no flash of the wrong theme.
- **6 Beginner Lessons:** Clear explanations, runnable examples, practice challenges, and revealable hints and solutions.
- **Interactive Python Sandbox:** Runs real Python 3 via **Skulpt**, with a built-in pure-JavaScript **Mini-Python** fallback runner for offline use.
- **12-Question Quiz:** Filterable by lesson topic, with instant bilingual feedback and best-score tracking.
- **Cheat Sheet:** 12 essential Python keywords and functions with one-click **Try** buttons that load examples directly into the sandbox.
- **Automatic Progress Saving:** Stores completed lessons, best quiz percentage, language, theme, and last sandbox code in `localStorage`.

---

## Project Structure

```text
.
├── index.html    # PyLearn MN/EN — all HTML, CSS, and JavaScript in one file
└── README.md     # Documentation (Mongolian first, English below)
```

---

## How to Run

### Option 1: Open Directly
1. Download or clone this folder.
2. Double-click **`index.html`** to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Switch languages using **🇲🇳 Монгол**, **🇬🇧 English**, or **🌐 MN + EN** in the header.
4. Click the sun/moon button next to the language switcher to toggle **Light / Dark** mode.

### Option 2: Run with a Local Server (Optional)
To serve the site on a classroom network:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/index.html`.

> **Tip for teachers:** Because the entire app lives in a single `index.html` file, it is easy to share via USB drive, Google Classroom, or chat.

---

## Curriculum (6 Beginner Lessons)

1. **Printing & Output (`print()`)** — Displaying text and numbers, quotes, and `#` comments.
2. **Variables & Data Types** — `str`, `int`, `float`, and `bool` (`True`/`False`).
3. **Basic Math & Strings** — Operators (`+`, `-`, `*`, `/`, `**`) and f-strings.
4. **Conditions (`if / elif / else`)** — Decision-making and 4-space indentation.
5. **Loops (`for & while`)** — `range()`, repetition, and counters.
6. **Lists & Functions** — Square-bracket lists (`[ ]`), `len()`, and defining functions with `def`.

Every lesson includes:
- Explanations in Mongolian, English, or side-by-side bilingual layout
- A runnable code example with a **▶ Try in Sandbox** button
- A practice challenge with revealable **💡 Show Hint**, **🔑 Show Solution**, and **→ Load solution in Sandbox** controls
- A **Mark Complete** tracker and Previous / Next lesson navigation

---

## Python Sandbox

- **Skulpt 1.2.0 Engine:** Executes Python 3 code directly inside the browser with a custom modal dialog for `input()` (no native browser pop-ups).
- **Offline Mini-Python Fallback:** If Skulpt cannot load from the CDN, the built-in JavaScript runner automatically takes over for basic `print()`, variables, math, f-strings, `if/elif/else`, `for ... in range()` / lists, `while` (with a 1000-iteration safety guard), `len()`, `int()`, `float()`, `str()`, `input()`, and simple `def` functions.
- **5 Starter Templates:** *Hello World*, *Calculator*, *Grade Checker*, *Loop Counter*, and *List Sum*.
- **Friendly Bilingual Error Hints:** Explains common errors (`SyntaxError`, `NameError`, `IndentationError`, `TypeError`, `ZeroDivisionError`) in plain Mongolian and English.
- **Toolbar Controls:** **Reset**, **Clear**, **Run**, and **Clear Output**.

---

## Quizzes & Cheat Sheet

### Quizzes
- **12 multiple-choice questions** (2 per lesson).
- Filter by a single lesson or take **All Topics (12 Qs)**.
- Instant right/wrong feedback with bilingual explanations.
- Best quiz percentage is saved and displayed in the top progress bar.

### Cheat Sheet
- Quick reference for 12 core entries: `print()`, `input()`, `int()`, `str()`, `float()`, `if / elif / else`, `for ... in`, `while`, `def`, `list [ ]`, `len()`, and `# comment`.
- Click **▶ Try** on any row to test its example in the sandbox immediately.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Tab` | Insert 4 spaces in the editor |
| `Ctrl+Enter` / `Cmd+Enter` | Run Python code |

---

## Local Storage Keys

All state is stored locally in the browser (no accounts or servers):

| Key | Stores |
| :--- | :--- |
| `pylearn_mn_en_state_v1` | Language mode, active tab/lesson, completed lessons, best quiz score, last sandbox code |
| `pylearn_theme` | `'light'` or `'dark'` theme preference |

To reset student progress on shared lab computers, clear site data in the browser or run `localStorage.clear()` in DevTools.

---

## External Dependencies & Offline Notes

- **Tailwind CSS CDN** (`cdn.tailwindcss.com`) — Styling and layout.
- **Google Fonts** (`Inter`, `JetBrains Mono`) — UI and monospace code fonts.
- **Skulpt 1.2.0** (`cdn.jsdelivr.net`) — Full in-browser Python 3 execution.

**Offline behavior:** Without internet access, Tailwind CSS, remote fonts, and Skulpt will not load, and the built-in offline Mini-Python fallback runner activates automatically for basic beginner scripts.

---

## Customizing Content

Teachers can easily edit or add content inside the `<script>` section of `index.html`:

- **`LESSONS`** — Add lessons with `id`, `icon`, `titleEn`, `titleMn`, `descEn`, `descMn`, `code`, `challengeEn`, `challengeMn`, `hintEn`, `hintMn`, and `solution`.
- **`TEMPLATES`** — Add starter snippets for the sandbox bar.
- **`QUIZ_QUESTIONS`** — Add questions linked to any lesson ID via `topic`.
- **`CHEAT_SHEET`** — Add keywords or functions with bilingual meanings and runnable examples.

---

## Publishing Tip

Host `index.html` for free on **GitHub Pages**, **Netlify**, or a school intranet so students can access it from a single link.