GitHub には ソースコード管理機能以外にも、様々なプロジェクト管理機能や問い合わせ機能など盛りだくさんです。

![image](https://user-images.githubusercontent.com/8575906/145517842-7e833c62-6bee-4bcf-ae97-9ae348800673.png)

# Code タブ

ソースコードを管理するための 各種機能があります

![image](https://user-images.githubusercontent.com/8575906/145518098-0482ec63-0697-4fc5-ba40-66bef8145a40.png)

## ブランチの作成方法

![image](https://user-images.githubusercontent.com/8575906/145518157-eb250ed7-166e-4e1f-abbd-0ecbad7cc4f1.png)

画像の Main ブランチ　が基本となります。
通常は、ここから各種開発ライン、本番リリース ラインなどを作成します。

第二回目に、全員で同じMainで開発すると、コンフリクト（ソースコードの競合）が起きて収集がつかなくなるので、自分の名前でブランチを切って開発します。

今から、s-ueno ブランチを作成する手順をスクショします

切りたいブランチ名を入力すると、もし存在すれば候補にでますが、存在しない場合は、create branch s-ueno のリンクが表示されます。

![image](https://user-images.githubusercontent.com/8575906/145518349-a10fea93-dbe0-4ac9-8f68-12eb1132afee.png)

あとは、このリンクを押下するだけです。

s-ueno ブランチが作成されました。

![image](https://user-images.githubusercontent.com/8575906/145518451-bc04971f-c038-4ccf-aa36-aedd7bc66982.png)


## Visual Studio Code から　ソースコードをクローン（取得）する方法

緑の Code ボタンを押下すると、小さなダイアログが表示されるので、画像のクリップボードにコピーボタンを押下します。

![image](https://user-images.githubusercontent.com/8575906/145518599-884f5cc6-474a-45e1-94b1-cc078e5da43b.png)

次に、Visual Studio Code を起動します

![image](https://user-images.githubusercontent.com/8575906/145518717-20a024d4-cb66-471d-9c66-714b8115589f.png)

この状態で F1 キー　を押下すると、コマンドベースでやりたい作業が選択できるようになります。

![image](https://user-images.githubusercontent.com/8575906/145518778-95d6a74c-82a8-4e39-a829-aae99539d87e.png)

Git: Clone を選択してください。

![image](https://user-images.githubusercontent.com/8575906/145518843-e4efe13e-a40c-4a13-afa3-f0126010fd65.png)

空白の箇所に先ほどクリップボードにコピーしたURLを張り付けて Enter を押下します。

ローカルPCのフォルダー選択画面が起動するので、C:\GitHub などわかりやすいフォルダを作成して、そのフォルダを選択して　OK　してください。

ソースコードが自動でダウンロードされた後に、Visual Studio Code で開きますか？といった英語のダイアログが右下に出ます

画像のとおりで、 Open を押下してください。

![image](https://user-images.githubusercontent.com/8575906/145519036-3eedb642-a621-4b88-9f71-c814b3107da4.png)

画像の認証画面が出た場合は、

![image](https://user-images.githubusercontent.com/8575906/145519120-0cf95fce-b858-4315-8c29-d7599534e00f.png)


YES　を押下してください。

ソースコードが開発できる準備が整いつつあります

![image](https://user-images.githubusercontent.com/8575906/145519214-14c87475-7a41-4996-9e0f-58938bc94814.png)


# Issue タブ

こちらが、GitHubでプロジェクト管理する際の チケット　の単位になります。

![image](https://user-images.githubusercontent.com/8575906/145519624-52e17620-4ee3-4263-a028-40ea3dabd8aa.png)

まずは、 New Issue を押下して初めての Issue チケットを作成しましょう！

私は この wiki 作成の Issue チケットを作成します。

タイトルと本文を記述し、右側のプロジェクト管理と連動する各種紐付けを行います。

![image](https://user-images.githubusercontent.com/8575906/145519839-0a615a2c-66f0-4fe5-9830-90eb732bf68f.png)


+ Assignees 
   + この作業チケットの担当者割り。複数人も可能
+ Label
   + あとでフィルタリングしやすいように、任意のタブを使用する。（基本タグ以外にも、その場で動的に新規タグを作成可能）
+ Project
   + かんばんボードで確認するように紐付ける場合に利用する
+ Milestone
   + Issueをマイストーン管理する場合に利用する


作成すると、現在 Issue番号が #1 として発行され、状態が Open であることが確認できます。

![image](https://user-images.githubusercontent.com/8575906/145520325-487c7263-b480-4b23-9abd-d5dc3043a93a.png)

Issue番号は、チェックイン（Commit）する際に利用することで、このチケットと実際のソースコードの紐付けが可能になります。


# Pull request タブ

GitHubで良く飛びかう用語の一つに　プルリク、プルリクエスト　があります。

CI-CD　でも利用します。

こちらは、第二回のハンズオンで利用するので、第一回目は読み飛ばしておいてください。


# Discussion タブ

こちら、GitHubの新規機能で、今までは、いろんな意見や会話を Issue ベースでやり取りしていましたが、それでは Issue が埋もれてしまうので、本質的に Issue　以外のコミュニケーション用の機能としてＧＡ　されました。

今回の学習でも、何か不明点があれば、こちらに記述することで、私を含めた管理者一同が回答いたします。

![image](https://user-images.githubusercontent.com/8575906/145521182-e8e921f3-f797-4bf3-97dc-08d62f60f12c.png)

全体アナウンスや、アイデアの投稿、または　Q＆Aのような質問など、Issueとは切り離して全体通知する機能です。

さっそく、一つ作成してみます。

![image](https://user-images.githubusercontent.com/8575906/145521363-f4c05496-aea7-44b2-9af6-3185c0896191.png)

カテゴリをアナウンスに設定し、タイトルと内容を記述して、Start Discussion を押下します。

![image](https://user-images.githubusercontent.com/8575906/145521428-4fe43c19-db36-4bbf-91ce-e7df4bda1890.png)

全体アナウンスなので、目立つ形で、このように表示されます。







