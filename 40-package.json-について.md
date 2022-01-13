# はじめに

package.json ファイルは、このようなモダン開発環境では、とても重要な役割を持ちます。

初回ソリューション構築などで、いわゆるチーフプログラマーやコードレビュアー　などチームの中でも高度スキルを有するエンジニアが、準備すればよく、一般の開発メンバーが手でメンテナンスすることは少ないと思います。

いくつか重要な事項を気づいたタイミングで補足していきます

## `npm run start` の仕組み

私たちは事前に準備されたソリューションを、Cloneして今回 react hooks の最新環境でデバック実行しています。　実はこの設定は、package.json ファイルに記述があるために実行できる状態となっています。

```

  "scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "lint": "eslint ./src/**/*.ts ./src/**/*.tsx",
    "typedoc": "cross-env NODE_OPTIONS=--max_old_space_size=8192 typedoc --exclude **/{node_modules, dist}/** --ignoreCompilerErrors --jsx react --out ./docs/ ./src/"
  },
```

npm run XXX の XXX の部分は、この scripts の中に宣言している　内部コマンドが実行された結果となります。　一般的に npm run start や build、test などを記述し、その中身は、react だったら、react のコンパイラーにビルドやデバック実行を指示したりします。

そのため、`npm run start` は　一般的な設定の一つで、このようなコマンドが明確にあるわけではないので注意が必要です。

多くのプロジェクトは、このコマンドで統一するようにScriptsタグに記述してくれています
