# mac

- v1.0.7をダウンロード
  - [swanky-v1.0.7-0b6ed86-darwin-x64.tar.gz](https://github.com/AstarNetwork/swanky-cli/releases/download/v1.0.7/swanky-v1.0.7-0b6ed86-darwin-x64.tar.gz)
- ダウンロードしたファイルを解凍
- swankyフォルダを↓に移動
  - /Users/自分のpc名
- ↓のファイルの最後に
- /Users/自分のpc名/.zshrc または /Users/自分のpc名/.bashrc の最後の行に↓を追加
  - export PATH=$HOME/swanky/bin:$PATH
- ターミナルで↓を実行する
  - /Users/自分のpc名/swanky/bin/node
  - 確認ダイアログがでてくる場合があるので開くを選択
  - Welcome to Node.js と表示されたらターミナルを閉じる
- 新しくターミナルを開いて↓のコマンドでswankyが動くことを確認
  - swanky --help