---
title: "ブロックを押して敵を閉じ込めるレトロゲーム「Asterisks」をsupertextモジュールで作った"
emoji: "✳️"
type: "tech"
topics: ["python", "pygame", "game", "retro"]
published: true
---

この記事は、Qiitaで公開している supertext モジュールを使ったゲームの紹介です。supertext については、こちらの記事をご覧ください。

https://qiita.com/fygar256/items/11b92b7285359f600b36

supertext は、昔の 40×25 文字表示のパソコンのキャラクタゲームを今のパソコンに移植するための Python モジュールです。8×8 ドットのオリジナルキャラクタを 256 種類まで定義して、画面に表示できます。

今回は、ブロックを押して敵(アスタリスク)を全部閉じ込めるパズルアクションゲーム「Asterisks」を、supertext で作りました。

![タイトル画面](/images/asterisks/title.png)

## どんなゲームか

フィールドには、押して動かせるブロックがたくさん置かれています。その中を、敵がランダムに動き回っています。

プレイヤーはブロックを押して、敵の周り 8 マスをすべて埋めていきます。周りに空きがなくなった敵は「閉じ込めた」ことになり、紫色に変わります。全部の敵を閉じ込めるとステージクリアです。敵に捕まるとゲームオーバーになります。

![プレイ画面](/images/asterisks/play.png)

ルールは次のとおりです。

- プレイヤーは 8 方向に動けます。
- 並んだブロックは、まとめて押せます。押す先に空きがないときは押せません。
- 敵の周り 8 マスが、ブロック、壁、他の敵で埋まると、その敵は閉じ込めたことになります。プレイヤーが隣に立っているだけでは、閉じ込めたことになりません。
- ステージをクリアすると、ステージ数とタイムに応じたボーナスが入ります。
- ステージが進むごとに敵が 1 匹増え、動きも速くなります。

## キャラクタ

supertext で定義したキャラクタを、次のコードで使っています。

| キャラクタ | コード | 色 |
|---|---|---|
| ブロック | 0x9f | 黄 |
| プレイヤー | 0x81 | 水色 |
| 敵 | 0xbb | 赤(閉じ込めると紫) |
| 壁 | 0x91 | 青 |

## 操作

| キー | 動作 |
|---|---|
| 矢印キー | 上下左右に移動 |
| テンキー 1〜9 | 8 方向に移動 |
| `7 8 9` / `u o` / `j k l` | 8 方向に移動 |
| P | 一時停止 |
| ESC | ギブアップしてタイトルへ |
| Q | 終了 |

`7 8 9` / `u o` / `j k l` は、キーボード上の `i` を中心とした配置です。移動キーを押し続けると、連続で動きます。

## 実行方法

pygame と numpy が必要です。

```
$ pip install pygame numpy
```

GitHub から `supertext.py` と `chars.txt` を取ってきて、同じディレクトリに下の `asterisks.py` を置いてください。

https://github.com/fygar256/supertext

```
$ chmod +x asterisks.py
$ ./asterisks.py
```

`asterisks.py` は、自分と同じディレクトリに `chars.txt` があれば、それを読み込みます。そのため、`supertext.py` の `path_to_chars` を書き換えなくても動きます。同じディレクトリに `chars.txt` がないときは、`supertext.py` の `path_to_chars` に設定されている `chars.txt` を使います。

オプションは次のとおりです。

| オプション | 意味 | 既定値 |
|---|---|---|
| `-b 数` | ブロックの数 | 400 |
| `-e 数` | 最初のステージの敵の数 | 5 |
| `-r` | 白黒反転(白背景)で表示 | なし |

## しくみ

### 仮想VRAMをそのまま盤面として使う

supertext は、画面に表示した文字を仮想VRAMにも記録します。`peek(x, y)` で、その位置の文字を読み出せます。そこで Asterisks では、盤面のデータを別に持たず、仮想VRAMをそのまま盤面として使っています。

```python
SPACE = chr(0)        # 空白(supertextの仮想VRAMでは空白はchr(0))
BLOCK = chr(0x9f)     # ブロック
PLAYER = chr(0x81)    # プレイヤー
ENEMY = chr(0xbb)     # 敵
WALL = chr(0x91)      # 壁
```

`poke(x, y, c)` で文字を書くと、画面と仮想VRAMが同時に更新されます。`peek(x, y)` で、移動先が空白かブロックかを調べられます。昔の BASIC で VRAM を直接 PEEK / POKE していたのと同じ書き方です。

### ブロックを押す

ブロックを押すときは、移動方向に並んでいるブロックの先を探します。その先が空白なら、そこにブロックを 1 つ書き足します。プレイヤーが先頭のブロックの位置に移動すれば、全体が 1 マスずれたように見えます。並んだブロックを 1 つずつ動かす必要はありません。

```python
def _push_blocks(self, dx, dy, screen):
    x = self.x + dx
    y = self.y + dy

    # ブロックの連鎖の終端を探す
    while screen.get_cell(x, y) == BLOCK:
        x += dx
        y += dy

    # 終端が空白なら先頭のブロックを終端に移す
    if screen.get_cell(x, y) == SPACE:
        screen.draw_block(x, y)
        return True
    return False
```

### 閉じ込めの判定

敵の周り 8 マスに、空白もプレイヤーもなければ、閉じ込めたと判定します。敵はプレイヤーのいるマスに動けるので、プレイヤーのマスも「空き」として数えます。

```python
def free_neighbors(self, x, y):
    """周囲8マスのうち空白またはプレイヤーのマスの数"""
    return sum(1 for dx, dy in NEIGHBORS
               if self.screen.get_cell(x + dx, y + dy) in (SPACE, PLAYER))
```

### キー入力

`supertext.getkeyboard()` は、キーが押された瞬間にキー名を返します。押しっぱなしの状態は `supertext.keys` に記録されます。Asterisks では、この 2 つを組み合わせてオートリピートを作っています。押した瞬間に 1 マス動き、0.25 秒押し続けると連続移動が始まります。

## ソースコード

asterisks.py

```python:asterisks.py
#!/usr/bin/env python3
"""
Asterisks - レトロ風パズルゲーム (supertext版)
ブロックを押して敵(アスタリスク)を全て閉じ込めるゲーム
"""

import argparse
import os
import random
import time

import supertext as st


# キャラクタコード
SPACE = chr(0)        # 空白(supertextの仮想VRAMでは空白はchr(0))
BLOCK = chr(0x9f)     # ブロック
PLAYER = chr(0x81)    # プレイヤー
ENEMY = chr(0xbb)     # 敵
WALL = chr(0x91)      # 壁

# フィールドサイズ(画面40x25のうち下2行はステータス表示)
FIELD_W = 40
FIELD_H = 23
STATUS_Y = 23

# 配色
NORMAL_PALETTE = {
    'bg':      (0, 0, 0),
    'wall':    (60, 90, 255),
    'block':   (255, 200, 0),
    'player':  (0, 255, 255),
    'enemy':   (255, 60, 60),
    'trapped': (160, 80, 220),
    'text':    (255, 255, 255),
    'status':  (0, 255, 0),
    'title':   (255, 255, 0),
}

REVERSE_PALETTE = {
    'bg':      (255, 255, 255),
    'wall':    (0, 0, 160),
    'block':   (170, 100, 0),
    'player':  (0, 0, 0),
    'enemy':   (210, 0, 0),
    'trapped': (130, 130, 130),
    'text':    (0, 0, 0),
    'status':  (0, 120, 0),
    'title':   (160, 0, 160),
}

# キー入力と移動方向のマッピング
MOVE_KEYS = {
    '7': (-1, -1),      # 左上
    '8': (0, -1),       # 上
    'up': (0, -1),      # 上(矢印)
    '9': (1, -1),       # 右上
    'u': (-1, 0),       # 左
    '4': (-1, 0),       # 左(テンキー)
    'left': (-1, 0),    # 左(矢印)
    'o': (1, 0),        # 右
    '6': (1, 0),        # 右(テンキー)
    'right': (1, 0),    # 右(矢印)
    'j': (-1, 1),       # 左下
    '1': (-1, 1),       # 左下(テンキー)
    'k': (0, 1),        # 下
    '2': (0, 1),        # 下(テンキー)
    'down': (0, 1),     # 下(矢印)
    'l': (1, 1),        # 右下
    '3': (1, 1),        # 右下(テンキー)
}

NEIGHBORS = [(dx, dy) for dy in (-1, 0, 1) for dx in (-1, 0, 1)
             if (dx, dy) != (0, 0)]


class InputHandler:
    """キーボード入力を処理するクラス(オートリピート付き)"""

    REPEAT_DELAY = 0.25     # 押しっぱなしでリピートが始まるまでの時間
    REPEAT_INTERVAL = 0.09  # リピート間隔

    def __init__(self):
        self.held = None
        self.next_repeat = 0.0

    def poll(self):
        """
        押されたキーのリストを返す
        移動キーを押し続けている場合はリピート入力も返す
        """
        now = time.monotonic()
        pressed = []
        while True:
            k = st.getkeyboard()
            if not k:
                break
            pressed.append(k)

        for k in pressed:
            if k in MOVE_KEYS:
                self.held = k
                self.next_repeat = now + self.REPEAT_DELAY

        if not pressed and self.held is not None:
            if st.keys.get(self.held):
                if now >= self.next_repeat:
                    pressed.append(self.held)
                    self.next_repeat = now + self.REPEAT_INTERVAL
            else:
                self.held = None

        return pressed

    def wait(self, accept, timeout=None):
        """
        acceptに含まれるキーが押されるまで待つ

        Returns:
            押されたキー。timeoutを過ぎたらNone
        """
        limit = None if timeout is None else time.monotonic() + timeout
        while limit is None or time.monotonic() < limit:
            for k in self.poll():
                if k in accept:
                    return k
            time.sleep(0.01)
        return None


class Screen:
    """supertextを使った画面描画を管理するクラス"""

    def __init__(self, reverse=False):
        self.palette = REVERSE_PALETTE if reverse else NORMAL_PALETTE
        st.bgcolor(self.palette['bg'])

    def put(self, x, y, ch, colorname):
        """(x,y)にキャラクタchを描画"""
        st.color(self.palette[colorname])
        st.poke(x, y, ch)

    def draw_space(self, x, y):
        self.put(x, y, ' ', 'text')

    def draw_player(self, x, y):
        self.put(x, y, PLAYER, 'player')

    def draw_block(self, x, y):
        self.put(x, y, BLOCK, 'block')

    def draw_wall(self, x, y):
        self.put(x, y, WALL, 'wall')

    def draw_enemy(self, x, y, trapped=False):
        self.put(x, y, ENEMY, 'trapped' if trapped else 'enemy')

    def get_cell(self, x, y):
        """指定座標のキャラクタを取得"""
        return st.peek(x, y)

    def text(self, x, y, s, colorname='text'):
        """(x,y)から文字列を描画"""
        st.color(self.palette[colorname])
        st.locate(x, y)
        st.putstr(s)

    def center(self, y, s, colorname='text'):
        """文字列をy行目の中央に描画"""
        self.text((st.XSIZE - len(s)) // 2, y, s, colorname)

    def clear(self):
        """画面を背景色でクリア"""
        st.clearscreen()
        if self.palette['bg'] != (0, 0, 0):
            for y in range(st.YSIZE):
                self.text(0, y, ' ' * st.XSIZE)

    def message_box(self, lines):
        """フィールド中央に枠付きメッセージを表示"""
        width = max(len(s) for s in lines) + 4
        height = len(lines) + 2
        x0 = (FIELD_W - width) // 2
        y0 = (FIELD_H - height) // 2
        for y in range(height):
            for x in range(width):
                if y in (0, height - 1) or x in (0, width - 1):
                    self.draw_wall(x0 + x, y0 + y)
                else:
                    self.draw_space(x0 + x, y0 + y)
        for i, (s, colorname) in enumerate(
                (l if isinstance(l, tuple) else (l, 'text')) for l in lines):
            self.text(x0 + (width - len(s)) // 2, y0 + 1 + i, s, colorname)

    def refresh(self):
        st.refresh()


class Enemy:
    """敵(アスタリスク)を管理するクラス"""

    def __init__(self, x, y):
        self.x = x
        self.y = y
        self.trapped = False

    def move(self, screen):
        """
        敵をランダムに移動
        空白またはプレイヤーがいる場所にのみ移動可能

        Returns:
            プレイヤーを捕まえたらTrue
        """
        new_x = self.x + random.randint(-1, 1)
        new_y = self.y + random.randint(-1, 1)
        cell = screen.get_cell(new_x, new_y)

        if cell == SPACE or cell == PLAYER:
            screen.draw_space(self.x, self.y)
            self.x = new_x
            self.y = new_y
            screen.draw_enemy(self.x, self.y, self.trapped)
            return cell == PLAYER
        return False


class Player:
    """プレイヤーを管理するクラス"""

    def __init__(self, x, y):
        self.x = x
        self.y = y

    def move(self, dx, dy, screen):
        """
        プレイヤーを移動
        ブロックがあれば押す処理も実行
        """
        target_x = self.x + dx
        target_y = self.y + dy
        cell = screen.get_cell(target_x, target_y)

        if cell == BLOCK and self._push_blocks(dx, dy, screen):
            cell = SPACE

        if cell == SPACE:
            screen.draw_space(self.x, self.y)
            self.x = target_x
            self.y = target_y
            screen.draw_player(self.x, self.y)

    def _push_blocks(self, dx, dy, screen):
        """
        連続するブロックを移動方向に押す

        Returns:
            押せたらTrue
        """
        x = self.x + dx
        y = self.y + dy

        # ブロックの連鎖の終端を探す
        while screen.get_cell(x, y) == BLOCK:
            x += dx
            y += dy

        # 終端が空白なら先頭のブロックを終端に移す
        if screen.get_cell(x, y) == SPACE:
            screen.draw_block(x, y)
            return True
        return False


class Game:
    """ゲーム全体を管理するメインクラス"""

    START_X = 20
    START_Y = 11

    def __init__(self, screen, num_enemies=5, num_blocks=400):
        self.screen = screen
        self.base_enemies = max(1, num_enemies)
        self.num_blocks = max(0, num_blocks)
        self.input = InputHandler()
        self.hiscore = 0
        self.score = 0
        self.stage = 1
        self.player = None
        self.enemies = []
        self.status_cache = None

    # ---- ステージ関連 ----

    def enemy_count(self):
        return min(self.base_enemies + self.stage - 1, 30)

    def enemy_interval(self):
        """敵が動く間隔(秒)。ステージが進むほど速くなる"""
        return max(0.12, 0.4 - 0.03 * (self.stage - 1))

    def free_neighbors(self, x, y):
        """周囲8マスのうち空白またはプレイヤーのマスの数"""
        return sum(1 for dx, dy in NEIGHBORS
                   if self.screen.get_cell(x + dx, y + dy) in (SPACE, PLAYER))

    def setup_stage(self):
        """ステージを初期化して描画"""
        scr = self.screen
        scr.clear()

        # 外周に壁を配置
        for x in range(FIELD_W):
            scr.draw_wall(x, 0)
            scr.draw_wall(x, FIELD_H - 1)
        for y in range(1, FIELD_H - 1):
            scr.draw_wall(0, y)
            scr.draw_wall(FIELD_W - 1, y)

        # ランダムにブロックを配置
        for _ in range(self.num_blocks):
            x = random.randint(1, FIELD_W - 2)
            y = random.randint(1, FIELD_H - 2)
            scr.draw_block(x, y)

        # プレイヤーを配置
        self.player = Player(self.START_X, self.START_Y)
        scr.draw_player(self.player.x, self.player.y)

        # 敵を配置(プレイヤーから離れていて、動ける余地のある空白を優先)
        self.enemies = []
        for _ in range(self.enemy_count()):
            empties = [(x, y)
                       for y in range(1, FIELD_H - 1)
                       for x in range(1, FIELD_W - 1)
                       if scr.get_cell(x, y) == SPACE]
            good = [(x, y) for x, y in empties
                    if max(abs(x - self.player.x), abs(y - self.player.y)) >= 5
                    and self.free_neighbors(x, y) > 0]
            if good:
                x, y = random.choice(good)
            elif empties:
                x, y = random.choice(empties)
            else:
                while True:
                    x = random.randint(1, FIELD_W - 2)
                    y = random.randint(1, FIELD_H - 2)
                    if scr.get_cell(x, y) == BLOCK:
                        break
            enemy = Enemy(x, y)
            self.enemies.append(enemy)
            scr.draw_enemy(x, y)

        self.status_cache = None
        self.update_trapped()

    def update_trapped(self):
        """
        各敵が閉じ込められているか調べ、表示色を更新

        Returns:
            全ての敵が閉じ込められていればTrue
        """
        all_trapped = True
        for enemy in self.enemies:
            trapped = self.free_neighbors(enemy.x, enemy.y) == 0
            if trapped != enemy.trapped:
                enemy.trapped = trapped
                self.screen.draw_enemy(enemy.x, enemy.y, trapped)
            all_trapped = all_trapped and trapped
        return all_trapped

    def draw_status(self, elapsed):
        """ステータス行を描画(内容が変わったときだけ)"""
        trapped = sum(1 for e in self.enemies if e.trapped)
        line1 = 'STAGE %02d  SCORE %06d  HI-SCORE %06d' % (
            self.stage, self.score, self.hiscore)
        line2 = 'TRAPPED %2d/%-2d  TIME %4d  P:PAUSE Q:QUIT' % (
            trapped, len(self.enemies), int(elapsed))
        status = (line1, line2)
        if status != self.status_cache:
            self.status_cache = status
            self.screen.text(0, STATUS_Y, line1.ljust(st.XSIZE), 'status')
            self.screen.text(0, STATUS_Y + 1, line2.ljust(st.XSIZE - 1),
                             'status')

    def play_stage(self):
        """
        1ステージ分のメインループ

        Returns:
            ('clear', 経過時間) / ('dead', 経過時間) / ('title', 0) / ('quit', 0)
        """
        start = time.monotonic()
        interval = self.enemy_interval()
        next_enemy = start + interval

        while True:
            now = time.monotonic()

            for k in self.input.poll():
                if k == 'q':
                    return 'quit', 0
                if k == 'escape':
                    return 'title', 0
                if k == 'p':
                    paused = self.pause()
                    start += paused
                    next_enemy += paused
                if k in MOVE_KEYS:
                    dx, dy = MOVE_KEYS[k]
                    self.player.move(dx, dy, self.screen)

            if now >= next_enemy:
                next_enemy += interval
                for enemy in self.enemies:
                    if enemy.move(self.screen):
                        return 'dead', now - start

            if self.update_trapped():
                return 'clear', time.monotonic() - start

            self.draw_status(now - start)
            self.screen.refresh()
            time.sleep(0.01)

    def pause(self):
        """一時停止。停止していた時間を返す"""
        t0 = time.monotonic()
        self.screen.text(0, STATUS_Y + 1, ' PAUSE  -  PUSH P KEY TO RESUME'
                         .ljust(st.XSIZE - 1), 'title')
        self.screen.refresh()
        self.input.wait(('p',))
        self.status_cache = None
        return time.monotonic() - t0

    # ---- 演出 ----

    def miss_effect(self):
        """プレイヤーが捕まったときの点滅"""
        x, y = self.player.x, self.player.y
        for i in range(8):
            if i % 2 == 0:
                self.screen.draw_player(x, y)
            else:
                self.screen.draw_enemy(x, y)
            self.screen.refresh()
            self.input.wait((), 0.12)

    def title_screen(self):
        """
        タイトル画面

        Returns:
            ゲーム開始ならTrue、終了ならFalse
        """
        scr = self.screen
        scr.clear()
        for x in range(st.XSIZE):
            scr.draw_wall(x, 0)
            scr.draw_wall(x, st.YSIZE - 1)
        for y in range(1, st.YSIZE - 1):
            scr.draw_wall(0, y)
            scr.draw_wall(st.XSIZE - 1, y)

        logo = ENEMY + ' ' + ENEMY + '  A S T E R I S K S  ' + ENEMY + ' ' + ENEMY
        x0 = (st.XSIZE - len(logo)) // 2
        for i, ch in enumerate(logo):
            if ch == ENEMY:
                scr.draw_enemy(x0 + i, 3)
            else:
                scr.text(x0 + i, 3, ch, 'title')

        scr.center(6, 'PUSH BLOCKS AND TRAP ALL ENEMIES!')

        legend = [(PLAYER, 'player', 'YOU'),
                  (ENEMY, 'enemy', 'ENEMY'),
                  (ENEMY, 'trapped', 'TRAPPED ENEMY'),
                  (BLOCK, 'block', 'BLOCK (PUSHABLE)'),
                  (WALL, 'wall', 'WALL')]
        for i, (ch, colorname, desc) in enumerate(legend):
            scr.put(11, 8 + i, ch, colorname)
            scr.text(14, 8 + i, desc)

        scr.text(6, 14, '7 8 9', 'status')
        scr.text(6, 15, 'U   O', 'status')
        scr.text(6, 16, 'J K L', 'status')
        scr.put(8, 15, PLAYER, 'player')
        scr.text(14, 14, 'MOVE : ARROW KEYS')
        scr.text(14, 15, '       TEN KEYS')
        scr.text(14, 16, '       7 8 9 U O J K L')
        scr.text(14, 17, 'P    : PAUSE')
        scr.text(14, 18, 'ESC  : GIVE UP')

        scr.center(20, 'HI-SCORE %06d' % self.hiscore, 'status')

        blink = True
        while True:
            scr.center(22, 'PUSH SPACE KEY  (Q:QUIT)' if blink
                       else ' ' * 24, 'title')
            scr.refresh()
            k = self.input.wait(('space', 'return', 'q'), 0.5)
            if k in ('space', 'return'):
                return True
            if k == 'q':
                return False
            blink = not blink

    # ---- 全体の流れ ----

    def run(self):
        while self.title_screen():
            self.score = 0
            self.stage = 1
            if not self.play_game():
                return

    def play_game(self):
        """
        ゲーム1回分

        Returns:
            続けるならTrue、終了ならFalse
        """
        while True:
            self.setup_stage()
            result, elapsed = self.play_stage()

            if result == 'quit':
                return False
            if result == 'title':
                return True

            if result == 'clear':
                bonus = 1000 * self.stage + max(0, 300 - int(elapsed)) * 10
                self.score += bonus
                self.hiscore = max(self.hiscore, self.score)
                self.draw_status(elapsed)
                self.screen.message_box([
                    ('STAGE %d CLEAR!' % self.stage, 'title'),
                    '',
                    'TIME  %4d SEC' % int(elapsed),
                    'BONUS %6d' % bonus,
                ])
                self.screen.refresh()
                self.input.wait(('space', 'return'), 3.0)
                self.stage += 1
                continue

            # result == 'dead'
            self.hiscore = max(self.hiscore, self.score)
            self.miss_effect()
            self.draw_status(elapsed)
            self.screen.message_box([
                ('GAME OVER', 'enemy'),
                '',
                'SCORE %06d' % self.score,
                '',
                'SPACE:RETRY  Q:QUIT',
            ])
            self.screen.refresh()
            k = self.input.wait(('space', 'return', 'q', 'escape'))
            if k == 'q':
                return False
            if k == 'escape':
                return True
            self.score = 0
            self.stage = 1


def main():
    """エントリーポイント"""
    parser = argparse.ArgumentParser(
        description='Retro game \'Asterisks\'', add_help=True)
    parser.add_argument('-b', help='number of blocks', type=int, default=400)
    parser.add_argument('-e', help='number of enemies', type=int, default=5)
    parser.add_argument('-r', help='reverse black and white',
                        action='store_true')
    args = parser.parse_args()

    # キャラクタデータはこのスクリプトと同じディレクトリにchars.txtがあればそれを使い、
    # なければsupertextの既定のchars.txtを使う
    local_chars = os.path.join(
        os.path.dirname(os.path.abspath(__file__)), 'chars.txt')
    if os.path.exists(local_chars):
        st.path_to_chars = local_chars
    st.setscreen('Asterisks')

    try:
        screen = Screen(reverse=args.r)
        game = Game(screen, num_enemies=args.e, num_blocks=args.b)
        game.run()
    finally:
        st.quitsupertext()


if __name__ == '__main__':
    main()
```

## おわりに

supertext を使うと、昔のパソコンのキャラクタゲームの雰囲気を、Python で手軽に再現できます。ぜひ遊んでみてください。
