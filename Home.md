# Hit & Blow (数当てゲーム)

## 目的

ゲームの作成を通して、プログラムの基本的なデータや制御構造を理解します。

サンプルコードには次の要素が盛り込まれています。

* データ
  * 数値
  * 文字列
  * 配列
  * 関数
* 制御構造
  * if
  * for
* 簡単なDOM操作

## 1. ゲームのルール

4桁の数字を言い当てるゲームです。プレイヤーは4桁の数字を予想します。最初はヒントが与えられませんが、プレイヤーの予想に応じて `Hit` と `Blow` が与えられます。プレイヤーは、それらを手掛りとして次の予想を立て、別の `Hit` と `Blow` を得ます。この手順を繰り返しプレイヤーは正解を導出します。

### 正解の数字

正解となる4桁の数字には、桁毎に別の数字が使われます。

1256, 6780, 0932 などが正解として適正で、 1981 などが正解になることはありません。

### Hit

`Hit` はプレイヤーの予想と正解の間で、数値と桁の位置が一致している数字の数を表します。

* プレイヤーの予想: 1234
* 正解: 8204

この例の場合は 2Hit となります。

### Blow

`Blow` はプレイヤーの予想と正解の間で、一致している数字の数を表します。桁の位置も一致している(Hitの条件に当てはまる)場合は、 `Blow` として数えられません。

* プレイヤーの予想: 1234
* 正解: 9012

この例の場合は 2Blow となります。

* プレイヤーの予想: 1234
* 正解: 1903

この例の場合は 1Hit, 1Blow となります。

### 課題 - 遊んでみる

http://syunta.github.io/Hit-and-Blows/

## 2. 準備

* このリポジトリ(`git@github.com:syunta/Hit-and-Blows.git`)をクローンします
* `preparation` ブランチに移動します

以降の作業はここに積み上げます。

それでは、おもむろに app.js を開いてプログラムを書き始めます。

## 3. メッセージの出力

最初に、プレイヤーへ `Hit` や `Blow` の数、ゲームの進行を知らせる部分から作ります。

メッセージの出力は printLog という名前の関数が担うことにします。

printLog は、messageを引数とし、`<textarea id="log" ... />` に、引数として受け取ったメッセージを出力します。

### 課題 - printLogを完成させる

課題は穴埋め形式です。

段階的に進めます。一番最初の項目が終わってから次の項目に進んでください。いっぺんに全て終わらせようとするのはスジが悪いです。

```javascript
function printLog(message) {

}
```

* ふつうに出力させてみてください。

* プレイヤーにテキストを操作されない限り、過去のメッセージを残すようにしてください。

* 新しいメッセージが一番上に出力されるようにしてください。

## 4. Hit を数える

countHits という名前の関数が担うことにします。

countHits は、ユーザーの予想(experiment)と、正解(answer)を引数に取り、Hit の数を返します。

ユーザーの予想や正解のデータは、**文字列** で構成されることにします。

つまり、countHitsは次のように振る舞います。

```javascript
countHits("1234", "9274");
// => 2
```

### 課題 - countHitsを完成させる

```javascript
function countHits(experiment, answer) {
  var hits = 0;
  // 頑張って Hit を数える
  return hits;
}
```

* 1桁だけの比較ができるようにしてください。

```javascript
countHits("1", "1");
// => 1
countHits("2", "1");
// => 0
```

* 2桁の比較ができるようにしてください。

```javascript
countHits("12", "12");
// => 2
countHits("23", "13");
// => 1
```

* 4桁の比較ができるようにしてください。

## 5. Blow を数える

countBlows という名前の関数が担うことにします。

countBlows は、ユーザーの予想(experiment)と、正解(answer)を引数に取り、`Blow` の数を返します。

countHitsと同様にユーザーの予想や正解のデータは、**文字列** で構成されます。

つまり、countBlowsは次のように振る舞います。

```javascript
countBlows("1234", "3149");
// => 3
```

### 課題 - countBlowsを完成させる

```javascript
function countBlows(experiment, answer) {
  // 頑張って Blow を数える
  return blows;
}
```

* 正解に同じ数字が含まれている場合、 `Blow` として数える単純な countBlows を作ってください。この時点では、`Hit` と `Blow` の区別は行いません。

```javascript
countBlows("1234", "1309");
// => 2 (Hit と Blow の区別をしていない)
```

* countBlows の内部で countHits を使い、正しく振舞う countBlows を作ってください。

## 6. 乱数を作る

正解となる数を生成する準備として、与えられた範囲内の正の整数を返す randomInRange という名前の関数を作ります。

randomInRange は次のように振る舞います。

```javascript
randomInRange(0, 3);
// => 0,1,2,3 のいずれかを返す
```

### 課題 - randomInRangeを完成させる

```javascript
function randomInRange(min, max) {
  return randomInteger; // min~max におさまる範囲のランダムな整数を返す
}
```

* 0以上1未満の乱数を返せるようにしてください。ヒント: Math.Random()を使うと楽です。

```javascript
randomInRange();
// => 0.5735230222344398
```

* 0以上、最大値以下の乱数を返せるようにしてください。

```javascript
rondomInRange(3);
// => 1.6328237531059801
```

* 範囲内の乱数を返せるようにしてください。

```javascript
rondomInRange(0, 3);
// => 2.0818157501053065
```

* 範囲内の正の整数を返せるようにし、randomInRangeが正しく振舞うようにしてください。

## 7. 正解となる数を生成する

generateAnswer という名前の関数が担うことにします。

正解のデータは文字列であることに注意してください。

generateAnswerは、次のように振る舞います。

```javascript
generateAnswer();
// => "3491"
```

### 課題 - generateAnswerを完成させる

```javascript
function generateAnswer() {
  // 頑張って正解となる数を作る
  return answer;
}
```

* rondomInRangeを使い、好きなように作ってください。色々な方法が考えられます。

## 8. ゲームを完成させる

必要な部品は全て完成しました。これまで作ってきた部品を使い、ゲームを完成させます。

### 課題 - startNewGameを完成させる

startNewGameでは、正解となる数を生成し、どこかに記憶させる必要があります。

```javascript
function startNewGame() {
  // generateAnswerを使い正解を作る
  // 正解をどこかに記憶させる
}
```

### 課題 - challengeを完成させる

challengeはプレイヤーの入力と正解を比較します。

正解だった場合、正解を知らせるメッセージを出力し、新しいゲームを開始します。

不正解だった場合、`Hit` と `Blow` の数を数え、メッセージとして出力します。

```javascript
function challenge() {
  // 入力と正解を比較する
  //   正解の場合、printLogで知らせ、startNewGameする
  //   失敗の場合、countHits/countBlows で Hit/Blow を数え、printLog で知らせる。
}
```

### 課題 - giveUpを完成させる

giveUpは、正解をメッセージで知らせ、新しいゲームを始めます。

```javascript
function giveUp() {
  // 正解を printLogで知らせ、startNewGameする。
}
```