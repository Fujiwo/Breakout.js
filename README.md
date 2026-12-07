# Breakout.js

A browser-based Breakout game built with plain JavaScript and the HTML Canvas API. This repository follows the [MDN 2D breakout game tutorial](https://developer.mozilla.org/docs/Games/Tutorials/2D_Breakout_game_pure_JavaScript) and presents it in both procedural and object-oriented styles.

ブラウザーで遊べる、JavaScript と Canvas API によるブロック崩しです。MDN のチュートリアルを題材に、通常版とオブジェクト指向版を段階的に比較できます。

![Breakout game screenshot](Documents/game01.png)

## What makes this repository useful

- **Compare two implementations:** `js/breakout.js` uses a procedural style, while `js/oobreakout.js` organizes the game into classes such as `Game`, `Ball`, `Paddle`, and `BrickSet`.
- **Learn incrementally:** numbered source files (`.1.js` through `.10.js`) correspond to the tutorial chapters, so you can follow how the game is built up.
- **See the design:** the object-oriented version includes a PlantUML class diagram in `Documents/PlantUML/`.
- **No build step required:** the game uses browser APIs and can be opened directly from its HTML page.

このリポジトリのポイントは、手続き型とオブジェクト指向の実装を比較できること、章ごとのコードで学習を追えること、クラス図で設計を確認できることです。ゲームの実行にビルドや追加ライブラリは必要ありません。

## Run the game

Open either HTML file in a modern web browser:

| Page | Version |
| --- | --- |
| [`breakout.html`](breakout.html) | Procedural |
| [`oobreakout.html`](oobreakout.html) | Object-oriented |

`breakout.html` loads `js/breakout.js`; `oobreakout.html` loads `js/oobreakout.js`.

### Controls

- Move the paddle with the **Left** and **Right arrow keys**, or move the **mouse** horizontally over the game.
- Break all bricks to win. You start with three lives.

操作方法：左右の矢印キー、またはゲーム画面上でのマウス移動でパドルを操作します。すべてのブロックを消すとクリアです。

## Follow the tutorial chapters

The numbered JavaScript files are chapter snapshots: `js/breakout.1.js`–`js/breakout.10.js` are the procedural steps, and `js/oobreakout.1.js`–`js/oobreakout.10.js` are their object-oriented counterparts.

| Chapter | Topic |
| --- | --- |
| 1 | Create the canvas and draw on it (キャンバスを作って描画) |
| 2 | Move the ball (ボールを動かす) |
| 3 | Bounce off the walls (壁で反射させる) |
| 4 | Add the paddle and keyboard controls (パドルとキーボード操作) |
| 5 | Handle game over (ゲームオーバー) |
| 6 | Build the brick field (ブロックを並べる) |
| 7 | Detect collisions (衝突を検出する) |
| 8 | Track the score and win (スコアと勝利判定) |
| 9 | Add mouse controls (マウス操作) |
| 10 | Finish the game (仕上げ) |

## Object-oriented design

The diagram shows the main classes and their relationships. The source diagram is in [`Documents/PlantUML/oobreakout.js.puml`](Documents/PlantUML/oobreakout.js.puml).

![Class diagram of the object-oriented implementation](Documents/PlantUML/oobreakout.js.puml.png)

## Author

Fujio Kojima, a software developer in Japan.

- Microsoft MVP for Development Tools - Visual C# (Jul. 2005 - Dec. 2014)
- Microsoft MVP for .NET (Jan. 2015 - Oct. 2015)
- Microsoft MVP for Visual Studio and Development Technologies (Nov. 2015 - Jun. 2018)
- Microsoft MVP for Developer Technologies (Nov. 2018 - Jun. 2025)
- [MVP Profile](https://mvp.microsoft.com/en-us/PublicProfile/21482)
- [Blog (Japanese)](http://wp.shos.info)
- [Web Site (Japanese)](http://www.shos.info)
- [Twitter](https://twitter.com/Fujiwo)
- [Instagram](https://www.instagram.com/fujiwo/)
