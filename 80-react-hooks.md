react hooks は、react が バージョンアップして、オブジェクト指向のレガシーな react class component から 関数型UIへの react function component へと進化を遂げたものになります。

react は日本語で検索すると、まだまだ　class component の説明をしているサイトが多く、また関数型の hooks は難解という理由で日本では敷居が高いように扱われていますが、stackoverflow でも見てわかる通り、世界ではサイトを構築する際に、この react hooks が ずっと首位を取り続けており、世界と日本のITレベルに大きな差が出ているところです。

ここでは、react hooks や redux についての知見が深まる内容をまとめて記述します。

# react hooks における画面の状態保持

react hooks では、画面の状態保持を行う方法が大きく二つあります

+ useState
+ redux

役割が異なり、それぞれ多用することになります

## useState

react hooks の組み込みのカスタムhooks で、コンポーネントに閉じた状態保持の機能になります。

コンポーネント指向と言われるデザインパターンが席捲しているなかで、コンポーネントに閉じた状態の保持と自動反映の機能を持ちます。

一般的な画面開発においては、こちらを利用します。



## redux

redux はサイト全体にかかわるステータス保持で、主にそのプロジェクトのチーフプログラマーなどが用意するものになります。

仕組みなどが難しく、開発者全員がゼロから開発できる必要はありませんが、チーフプログラマーが理解して定義してもらえると、有用に使える機能の一つです。

redux には大きく分けて二つの役割を持ちます

 + コンポーネントをまたがる状態保持
 + ローカルに状態を永続化（次回ブラウザ起動時に前回までの情報を記録）

前者では、画面を構築する際には、親子関係以外にも、まったく異なるタイトルバーにあるボタンから、内部のコンテンツに更新がかかる状況などあり、コンポーネントを大きく跨いで状態を共有するシーンも多々あります。

最も簡単なもので、画面全体にオーバレイを表示するパターンがあります。
ダイアログや、各個別のコンポーネントでWEBサービスを呼び出したり、更新したりしている最中など、少し時間がかかる際に、サイトには waiting overlay を　かけることが良くあります。

この例ではボタンを押下したタイミングで3秒かかる処理があり、その最中に画面にオーバレイがかかります。

![image](https://user-images.githubusercontent.com/8575906/145912954-0ed69018-7195-4d66-ae38-fd5c680abd3d.png)

![image](https://user-images.githubusercontent.com/8575906/145913027-411d8a75-f985-4834-9a9b-ee03dc8d3388.png)

各開発者は view フォルダの中の自身のコンポーネントのみに閉じた開発を行いますが、サイト全体にオーバレイをかける場合などは、もっと上位に定義したコンポーネントに機能を組み込みます。

　※ここでは詳細を省きますが、 App.tsx に Redux を利用して、画面のオーバレイを出すための仕組みが実装されています

redux を使うことで、依存度がない状態で、まったく親子関係を伴わない各コンポーネント間で状態を連動することができます。

このサンプルは main のリポジトリの sampleReduxOverlay に実装があります。最新を取得し、新しいブランチを切るなどして実装を確認してください。

![image](https://user-images.githubusercontent.com/8575906/145913884-bccd52c3-1635-4ac9-842d-305759af3c3f.png)


そのほかに、ローカルに状態を保持できることも redux の最大のメリットの一つです。

今までのWEBアプリケーションでは、画面起動時の初期化処理などで、WEBサービスを実行し、その戻り値の画面初期情報を取得し、初めて画面が起動する流れとなります。

この仕組み上、画面起動に時間がかかる、オフラインで動かすことができない　などWEBサービス固有の様々な課題が出てきます。

ただし、redux を利用することで、これらの問題が依存関係をなくした上で実現できます。

redux はコンポーネント間の依存度がなく状態が共有できる上に、その状態はローカル端末に保存されます。

　※状態は localstorage へ自動で保存される。　ブラウザのF12開発者ツールでも、その中身は確認できる

つまり、従来の画面起動とはことなり、画面は　redux のモデルをバインドするだけです。

データは、前回起動していれば、そこまでの状態が表示され、初めて起動する際には redux で定義した 初期状態のデータが表示されます。

画面起動とは別に webサービスを発行する カスタムhooks を作成し、そのカスタムHooks内で初期情報取得Webサービスの戻り値を redux のstore へ書き戻します。

そうすることで、自動的に画面には最新の情報が更新されるので、今までのように画面起動初期化などが不要になります。

redux の　store を利用して画面にバインドするサンプルは main のリポジトリの sampleResuxOverlay2 に実装があります。最新を取得し、新しいブランチを切るなどして実装を確認してください。

![image](https://user-images.githubusercontent.com/8575906/145914551-fb15faa3-9fbf-4da0-a46f-34fc9b4f4b55.png)

### redux の基本構成

redux では、各状態を宣言するため三つのファイルを宣言します。

![image](https://user-images.githubusercontent.com/8575906/145920829-d8e29775-7f29-41c7-826b-2cee6dfc1d8c.png)

+ action.ts
+ model.ts
+ reducer.ts

順を追って説明いたします。最初に定義するのは、model.ts です。

こちらでは、純粋に画面で共通的に扱いたいモデルと、初期状態の二つを宣言します
新規追加した例では

```
export interface ICard {
  title?: string;
  description?: string;
}
export interface ICards {
  cards: ICard[];
}
export const initialCards: ICards = {
  cards: [],
};
```
`ICards` が 共通的に扱いたいモデルで、そのモデルが store から取得できない（初期状態）の場合の定義を `export const initialCards: ICards` として宣言します

次に action.ts です。

```
import { ICards } from "./model";
import { IActionBase } from "../IActionBase";

interface ICardsType extends ICards, IActionBase {}
export const UPDATE_CARDS = "UPDATE_CARDS";
export function updateCards(state: ICards): ICardsType {
  return {
    type: UPDATE_CARDS,
    ...state,
  };
}

export const REMOVE_CARDS = "REMOVE_CARDS";
export function remoceCardsAll(): ICardsType {
  return {
    type: REMOVE_CARDS,
    cards: [],
  };
}
```

ここで宣言した `updateCards` 関数や `remoceCardsAll` は 各コンポーネントが状態を更新する際に呼び出すことになります。

この呼び出しを受け取るのが、reducer.ts　です。

その際に、純粋なモデルとセットで、どの命令を受けて何を行うのかを、モデルとは切り離して type: string としてセットで渡します。

データを更新する命令と、全て削除する命令の二つを定義しています。

reducer.ts　は、redux が自動的に呼び出す関数です。チーフプログラマーは、redux にこの関数を登録します。

![image](https://user-images.githubusercontent.com/8575906/145933679-35acb2a3-a5fc-4ed4-81ce-a723d17df2b6.png)

reducer では、指定された命令毎に適切な状態のモデルを新規で作成し、値を返す関数を作成します。

```
export function cardReducer(
  state: ICards = initialCards,
  action: IActionBase
): ICards {
  switch (action.type) {
    case UPDATE_CARDS:
      return { ...state, ...action };
    case REMOVE_CARDS:
      return { cards: [] };
    default:
      return state;
  }
}
```

この例では、命令の type が UPDATEの時と、REMOVEの時で返す値を切り替えています。

また、Redux が自動的に呼び出すため、命令以外の場合の default の実装も必要です。

これらをチーフプログラマーが準備することで、開発する際の利便性が向上します。

二回のハンズオンで全て理解するのは難しいですが、サンプルソースがあるので、いつか時間をかけて取り込めれば幸いです。




