# macの場合

- v1.0.7をダウンロード
  - [swanky-v1.0.7-0b6ed86-darwin-x64.tar.gz](https://github.com/AstarNetwork/swanky-cli/releases/download/v1.0.7/swanky-v1.0.7-0b6ed86-darwin-x64.tar.gz)
- ダウンロードしたファイルを解凍
- 解凍されたswankyフォルダを↓に移動
  - /Users/自分のpc名
- /Users/自分のpc名/.zshrc または /Users/自分のpc名/.bashrc の最後の行に↓を追加
  - export PATH=$HOME/swanky/bin:$PATH
  - .zshrc, .bashrcは不可視ファイルなので、見つからない場合は「mac 不可視ファイル 表示」で検索してみてください
    - https://pc-karuma.net/mac-shotcut-key-show-hidden-files/
- ターミナルで↓を実行する
  - /Users/自分のpc名/swanky/bin/node
  - 確認ダイアログがでてくる場合があるので開くを選択
  - Welcome to Node.js と表示されたらターミナルを閉じる
- 新しくターミナルを開いて↓のコマンドでswankyの使い方が表示されることを確認
  - swanky --help