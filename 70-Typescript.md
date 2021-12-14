TypeScript は 現在WEBサイトの構築だけではなく、サーバーサイドのプログラミングや、Nativeアプリのプログラミングなど幅広い領域で利用されるようになりました。

また stackoverflow の人気ランキングでも不動の首位争いの言語の一つとして人気があります。

この理由は、この言語が型セーフであるにも関わらず、高い拡張性を持つことや、関数型プログラミングを意識した機能が多く取り入れられていることなどが上げられます。

TypeScript は JavaScript のスーパーセット（上位互換言語）となり、基本のjavascript と同じように記述することも可能です。

また、作成者が C# の作成者と同じ アンダース・ヘルスバーグ　という言語開発者の第一人者で、C#の構文とも非常に似ています。

ただし、TypeScriptは現在進行形の言語で、固有の書き方も多く存在し、一見するとわからないものも数多くあります。

たとえば、スプレッド演算子などがその一つになります。

以下のソースコードは、二つの配列をマージするサンプルです

```
  const array1 = [1, 2, 3];
  const int1 = 1;

  /** [1, 2, 3, 4] となる */
  const newArray1 = [...array1, int1];

  const array2 = [4, 5, 6];
  /** [1, 2, 3, 4, 5, 6] となる */
  const newArray2 = [...array1, ...array2];
```

[MDNのサイト](https://developer.mozilla.org/ja/docs/Web/JavaScript/Reference/Operators/Spread_syntax)や
[TypeScript Deep Dive のサイト](https://typescript-jp.gitbook.io/deep-dive/future-javascript/spread-operator)に
それらの詳細が記述してあります。

これらの機能は、今後TypeScriptで関数型プログラミングをする際の mix-in の機能をより柔軟に使う際に頻発するパターンになります。

この FISA サンプルの中で、一見するとわからなかったTypeScropt のソースコードについて、こちらで説明できればと思います。


