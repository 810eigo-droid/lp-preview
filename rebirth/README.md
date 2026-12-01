# RE:BIRTH デザイン確認用

> 2026-12-01：案件終了。過去の案（b・c・c3・gold・v1）は `zz-boto/` にまとめた。**rebirth/ と rebirth/c2/ のURLは変えていない**（ポートフォリオ・引き継ぎ用）。

最新版7セクション原稿に対応。写真は仮枠。予約先は公式LINEの暫定リンクです。

images/ に以下のWebP画像を追加すると枠を自動置換します。hero.webp（頬・フェイスライン）、concerns.webp（女性の表情）、neck.webp（首）、decollete.webp（デコルテ）、treatment.webp（セミオーダー施術）、hands.webp（手の密着感）、owner.webp（オーナー）、offer.webp（初回体験）。画像なしでも枠を表示します。

WordPress用HTMLは非公開taf-clientの clients/rebirth/delivery/wordpress-block.html。CSSは #rebirth-lp 内に限定。画像URLはWordPressのメディアURLに変更して使用。テーマ・権限によるHTML属性の削除有無は実環境で確認が必要です。

## V1保存とセクション画像

変更前のページは `zz-boto/v1/index.html`、画像は `zz-boto/v1/images/` に固定保存。現行は画像 section01.png / section02.png を使用。FVボタンは画像上のリンク領域。復元する場合は v1/index.html を index.html に、v1/images の画像を images にコピーする。動画は外部WordPress URLのため、元動画が変更されればV1の動画も変わる。

## B案ファーストビュー（2026-11）

B案（`zz-boto/b/index.html`）のFVは `hero-b-headline.png`（見出し）と `hero-b-ribbon.png`（奈良・学園前リボン）を使用。どちらも `hero-b-latest.png` からの切り出し。「たるみ改善フェイシャル体験」・料金・予約ボタンはHTML文字。

## B案 動画セクション（2026-11）

01〜03の3動画と説明文を削除し、縦長動画1本＋短い説明文の `rb-b-movie` に統合。新動画が届くまで動画は re_birth-lp.mp4（WordPressメディア）、表紙は同動画から切り出した `movie-poster.jpg`。

## 色合い見本（赤・黒・ゴールド）

`zz-boto/gold/index.html` は冒頭のみの色合い見本（A案・B案とは別ページ）。画像は `hero.webp` と、支給ロゴから切り抜いた `logo-gold.png` を使用。

## C案・文章確認用（2026-11-15）

`zz-boto/c/index.html` は櫻井様の制作指示書（11/15）に沿った文章確認用ページ。赤・ゴールド・白・黒。黄色の枠は確認メモ、破線枠は写真差し替え位置。動画は `movie-loop.mp4`（無音・540×960に圧縮、自動再生ループ用）。A案・B案・gold見本は変更なし。
