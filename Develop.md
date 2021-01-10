# 開発の手順

## 必要なもの

    Docker（※Dockerがなければ直接インストールしたnodejsでもOK）
    VSCode

## プロジェクトの構成

Cloneしたプロジェクトのルートディレクトリの下に「doc」ディレクトリを作って、そこでNLPDate.github.ioをCloneします。

    NLPDate
      main -> nodejsのソースコード
      bin -> コマンドプロンプト、bashで動かすためのバッチ群
      launcher -> ビルド用バッチ
      doc -> NLPDate.github.ioをCloneする
      modern -> ポリフィルのないビルド生成物
      es2015 -> ポリフィルの入ったビルド生成物

## プロジェクトの開き方

プロジェクトをCloneした後、プロジェクトのルートディレクトリをVSCodeで開きます。

## ビルドの手順

Dockerを起動した状態でlauncherの下にあるバッチファイルをダブルクリックします

    launcher/windows/build.bat をダブルクリック：ビルドします
    launcher/windows/release.bat をダブルクリック：ドキュメントを更新した後、リリースビルドします
    launcher/windows/test.bat をダブルクリック：自動テストを実行します
    launcher/windows/format.bat をダブルクリック：全ファイルに対して自動フォーマットを実行します
