# Cool Games — English Teaching Toolkit

A browser-based collection of interactive English-learning games and classroom tools maintained by an English teacher, Tatyana Alyamovskaya. The project makes reusable teaching software accessible to teachers who need ready-to-use activities without installing a complex learning platform.

**[Play online](https://altatiana7.github.io/cool-games/)** · [Source code](https://github.com/altatiana7/cool-games) · [Contributing](CONTRIBUTING.md) · [Code license](LICENSE)

## What is available

The current catalog contains 14 games covering vocabulary, grammar, listening, speaking, writing and exam practice. The catalog is searchable and organized by skill and language level. Examples:

| Tool | Classroom use |
| --- | --- |
| Listening Expedition | B1 listening exercises with playback controls |
| Shopping Secrets | Timed reading and memory challenge |
| Word Formation | Team-based word-formation practice |
| Word Walls | Vocabulary practice and review |
| Sentence Builder | Verb forms, tenses and mixed review |

The project is being opened to the wider teaching community. External adoption and usage metrics have not yet been established.

## Quick start

1. Open the [live catalog](https://altatiana7.github.io/cool-games/) and choose an activity.
2. To develop or adapt the catalog, clone this repository.
3. From its root, run `python3 -m http.server 8000` and open `http://localhost:8000`. Use a local HTTP server rather than opening the catalog as a file, because it loads `games.json` with Fetch.
4. Individual games may have their own media or speech dependencies. Internet access may be required for externally hosted assets and speech services; offline behavior varies by activity.

## Project structure

- `index.html` — public catalog and filters.
- `games.json` — game metadata, level, skills, thumbnails and file names.
- `games/` — HTML game implementations and media.
- `admin.html` — optional owner maintenance interface. It is not required to play games. Do not enter a personal token on a shared classroom device or an untrusted site. Never commit tokens.

## How to contribute

Report an issue with the activity name, steps to reproduce it, browser and expected/actual behavior. Teachers can suggest new original exercise sets, accessibility improvements and classroom feedback. Developers can improve navigation, game mechanics and validation. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Licensing and educational content

Original software code that the project owner and contributors have the right to license is available under the [MIT License](LICENSE). This does **not** make textbooks, question banks, third-party media, or other educational content open-licensed. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) before copying or redistributing material. This independent project is not affiliated with any textbook publisher or examination authority.

## Русский

**Cool Games** — каталог интерактивных игр и тренажёров по английскому языку для преподавателей. Откройте [сайт](https://altatiana7.github.io/cool-games/), выберите навык и уровень. Для адаптации программного кода используйте GitHub и инструкции выше. Будем рады реальным отзывам коллег, сообщениям об ошибках и предложениям по развитию. Лицензия MIT распространяется только на авторский код, на который правообладатели вправе предоставить такую лицензию; учебные тексты и медиа не лицензируются автоматически.
