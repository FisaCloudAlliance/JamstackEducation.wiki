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


## `npm install xxx ` と `npm install xxx --save-dev` の違い

npm install の流れとしては、コンパイルして配布する必要があるモジュールと、開発時には必要だけど、コンパイルしてブラウザに配布する必要がないものの2種類に分かれます。

`npm install xxx ` は開発時にも、コンパイルしてブラウザに配布する資材にも含む必要があるものをこちらでインストールします。
大部分はこちらです。

それとは別に、開発時には必要だけど、配布する必要がないものは、--save-devオプションを付けてインストールします。

これらはインストールすると、package.json ファイルの　dependencies　タグ、および　dependencies　に追加されます。

OSSの中では、TypeScriptではなく、Javascript のみで開発・配布していないモジュールなどもあります

これらを型安全なTypeScriptで利用する場合、@types/XXX　のような型だけ配布するようなnpmも豊富にあります。

こういった開発時には必要だけど、配布する必要がないもののために、--save-devオプションによるインストールがサポートされます。















