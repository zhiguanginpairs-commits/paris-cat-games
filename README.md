# Paris Cat Games 巴黎猫小游戏

Two tiny browser games starring **Chat Parisien**, a chibi watercolor orange cat in a navy beret and red scarf, collecting croissants around Paris. No build step, no dependencies — open `index.html` and play.

两款浏览器小游戏，主角是戴深蓝贝雷帽、红围巾的水彩Q版橘猫「巴黎猫」。无需构建、零依赖，打开 `index.html` 即可游玩。

Deux mini-jeux navigateur avec **Chat Parisien**, un chat roux chibi à l'aquarelle, béret bleu marine et écharpe rouge, qui collecte des croissants à Paris. Aucune compilation, aucune dépendance : ouvrez `index.html` et jouez.

## Games 游戏 Jeux

| Folder | Game | Gameplay |
| --- | --- | --- |
| [`paris-cat-croissant/`](paris-cat-croissant/) | 巴黎猫接可颂 · Catch the Croissants | 90 秒接物：移动猫咪接住掉落的可颂和咖啡，躲开水滴，掉落速度由慢变快 |
| [`paris-cat-plaza/`](paris-cat-plaza/) | 巴黎猫广场大收集 · Plaza Collection | 60 秒俯视收集：在巴黎广场自由移动收集可颂咖啡，躲鸽子和水坑 |

## Play 游玩 Jouer

- **Locally / 本地 / En local** : open either game's `index.html` in any modern browser (phone or desktop).
- **GitHub Pages** : enable Pages on this repo (Settings → Pages → deploy from `main` branch, root folder), then visit
  `https://<your-username>.github.io/paris-cat-games/paris-cat-croissant/` and
  `https://<your-username>.github.io/paris-cat-games/paris-cat-plaza/`.

## Tech 技术栈 Technique

- Pure HTML / CSS / JavaScript (Canvas 2D), single self-contained `index.html` per game (art assets inlined; source art also kept in each game's `assets/` folder).
- AI-generated watercolor sprites, transparent PNG frames; synthesized WebAudio sound effects, no audio files.
- Bilingual UI （中文 / Français), touch + keyboard controls, responsive phone/desktop layout.

## License 许可 Licence

MIT — see [LICENSE](LICENSE). Artwork is AI-generated for this project and released under the same license.
