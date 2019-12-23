## 始め方

Quicintを使用する為には、下記の2つの設定ファイルを使える状態にする作業が必要です。いずれも簡単に完了できます。
- `env.json.sample`：環境依存設定
- `setting.json `：制作サイト設定

### env.json
1. `env.json.sample`を`env.json`へリネームします。
2. `publishDir`のPATHを適当な値にします。例）macOSのデスクトップ：/Users/higa/Desktop
3. `browsersync`の`browser`の値を適当な値にします。同一ブラウザでも使用するOSによってブラウザ名の指定は異なる事があります。[参考：Browser Sync](https://www.browsersync.io/docs/options#option-browser)

### setting.json
1. 各項目を必要に応じて適当な値に設定します。

以上です。後はローカルサーバーを起動させ、制作を進める事が出来ます。