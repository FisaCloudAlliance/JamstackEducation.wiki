# はじめに

Visual Studio Code は無料で利用できる高機能エディタになります。基本的に何も拡張機能を入れていないとただのメモ帳ですが、自信の開発言語などに応じた拡張機能を入れていくことで、様々な開発言語で開発することができます。

StackOverFlow　の開発ツールの人気ランキングでは、Visual Studio Code は 数年前より首位争いを繰り広げています

![image](https://user-images.githubusercontent.com/8575906/149251376-998f3a27-2f6e-4c7a-a7ff-4e34a9536b5f.png)

![image](https://user-images.githubusercontent.com/8575906/149251457-e9b63ca8-00f3-4c3e-ad06-114ea722857f.png)

今回はこのエディタを利用して、ビルドやデバックを行う方法を学習します

## GitHub で Clone したソースコードがどのブランチで作業しているか確認する

GitHubでのCloneのやり方は[コチラ](https://github.com/FisaCloudAlliance/JamstackEducation/wiki/20-GitHub-%E4%BD%BF%E3%81%84%E6%96%B9#visual-studio-code-%E3%81%8B%E3%82%89%E3%82%BD%E3%83%BC%E3%82%B9%E3%82%B3%E3%83%BC%E3%83%89%E3%82%92%E3%82%AF%E3%83%AD%E3%83%BC%E3%83%B3%E5%8F%96%E5%BE%97%E3%81%99%E3%82%8B%E6%96%B9%E6%B3%95)

無事にCloneできた場合、自身がCloneしたソースコードは、どのブランチで作業しているか、まずは確認する必要があります。

確認の方法は画像左下の青色でマークしている箇所で分かります

![image](https://user-images.githubusercontent.com/8575906/149252720-a097a31c-c05e-4ee2-b2a8-ec33b5868fb1.png)

こちらの画像では、 main となっており、main のソースコードで作業していることになります。

今回は、自信のブランチで作業する必要があるため、まずは、ここをクリックして自身のブランチへ切り替えます

main をクリックすると、origin/XXX のような形で、ブランチを選ぶことができます。

![image](https://user-images.githubusercontent.com/8575906/149252996-840b8512-5b7e-4def-b98a-f8e591fb76bb.png)

もしこのリストに自分のブランチが表示されていない場合は、ローカルのブランチリストの情報と、最新のGitHubのプロジェクトのブランチの情報が同期が取れていないので、fetchを利用して、環境の同期をとる必要があります。

画像のクルクルのマークをクリックするだけで、環境の同期が取れます。

![image](https://user-images.githubusercontent.com/8575906/149253177-53f6e280-2bfd-426b-ba55-e3e220443cbb.png)

このように、先ほどの画像とは異なり、mainをクリックすると最新のブランチのリストが表示されるようになりました。

![image](https://user-images.githubusercontent.com/8575906/149253566-44c7903f-cf61-4766-a007-fc9db8046f49.png)

選択すると、無事にMainから選択した名前のブランチへ切り替わることができました

![image](https://user-images.githubusercontent.com/8575906/149254031-74dad149-5ca8-45cb-8459-7e565169864f.png)


## GitHub の ブランチの考え方（補足）

Azure DevOps や TFS、VSS　などのブランチ管理は、物理ディレクトリが分かれるような管理体系です

そのため、ローカルPCには、ブランチ分のディレクトリが増えていくため、ハードディスクの容量を圧迫するような事もたびたびあります。

ところが、GitHubがホスティングするGitのブランチ管理は、ディレクトリは一つしか存在しません。　分散管理システムを利用しており、ブランチを切り替えた場合、ソースコードやディレクトの差分を判断し、ローカルのディレクトリの中身を自動的に切り替えてくれます。

Gitが爆発的に人気を博した理由の一つに、このようにブランチの管理体系がとてもスムースなことが一つ上げられます。


# npm install 

モダンWEBで開発する場合は、npmというOSSの外部ライブラリは必ず利用します。　たとえば、TypeScriptのコンパイラーや、react のビルドのエンジンなども、このnpmを利用して取得します。

ソースコードを初回Cloneした場合、もしくは開発者が新しく npm のライブラリを導入した場合などにこの コマンドを VS Code の terminal　を利用して打つことでローカル環境にダウンロードして利用することが可能になります。　一度入れてしまえば、新しいライブラリを追加しない限りは何度も実行しなくても大丈夫です。

まず、Visual Studio Code　の メニューの terminal を選択します。

![image](https://user-images.githubusercontent.com/8575906/149256866-489785e8-1957-4237-979e-932e72c27d00.png)

ちなみに、一度でも起動すると前回の起動情報を覚えて次の画面のようにターミナルが起動した状態から始まるので、このターミナル起動の作業も初回のみでOKです。

そうすると、このように VS Code 上にターミナルが使えるようになります。

![image](https://user-images.githubusercontent.com/8575906/149257251-9e5297d7-021e-4f5c-8193-410d79702d86.png)

このターミナルを利用して、外部ライブラリのインストールやビルドなどを行います。

GUIに慣れていると不安感を覚えますが、頻繁に利用するコマンドは二つ三つほどで、一度打てばエディタが記憶して　↑キー　押下で前回入力コマンドが切り替わるので、とても使いやすいCUIとなっています。

ターミナルが出ていないメンバーは、次に newterminal を選択します。

![image](https://user-images.githubusercontent.com/8575906/149257210-dfef3aa2-b333-4f24-82ac-4134f0a8efef.png)

すると、ターミナル画面が利用できるようになります。

ここで、初めてCloneしたメンバーは、まず最初に次のコマンドを入力して enter を押下します

`npm install`

そうすると、自動的にライブラリのインストールが始まります。

![image](https://user-images.githubusercontent.com/8575906/149257608-598326f5-30f6-4da3-ac7a-a04534d3ca89.png)

初めてインストールする場合は、キャッシュなどが聞いていないため、10分ほど時間がかかります。

一度でも利用したことがあるメンバーであれば、すぐに終わります。

こちらが終了した画面です。

![image](https://user-images.githubusercontent.com/8575906/149257720-ac26a305-7c10-491b-a61c-133c88b7f0d5.png)


# npm audit fix

`npm install` を実行した場合は、次に　`npm audit fix`　を実行します。　これは、npm install とセットでやるものと覚えてください。

npmのライブラリは、様々なOSSを組み合わせれて作成・提供されています。　OSSが内部で利用する異なるOSSの内部が利用する異なるOSS・・・・のように、複雑な構成となっており、その中では一部のライブラリが古いモジュールのまま更新がかかっていない場合などがあります。

そこで自動的にnpmコマンドが判断し、古いモジュールがあるので最新化してください　というアドバイスがこの `npm audit fix`　になります。

画像では、22個のうち、優先度が低いものや最新化した方がよいものなどがアドバイスされています。指示に従い、最新化しましょう

![image](https://user-images.githubusercontent.com/8575906/149258082-ada31af0-0d1e-44dd-a83a-27201df452f5.png)

無事に更新できました！

![image](https://user-images.githubusercontent.com/8575906/149265880-be0b2a5b-d037-4295-878c-bfbcbadefeb6.png)

# npm run start

ここまでで、ローカル上でアプリを起動する準備が整いました。

いよいよ実行です。

`npm run start` コマンドを実行し、ビルドが行われてサイトがローカル上で起動することを確認します

![image](https://user-images.githubusercontent.com/8575906/149266059-5e731149-5dd8-4049-aec4-a15ec0e1737f.png)

無事にローカルホストでreactの開発したWEBアプリが起動できます

![image](https://user-images.githubusercontent.com/8575906/149266151-474ff58d-2e59-4530-9d51-251bd19b4e9d.png)


ソースコードを修正すると、リアルタイムでコンパイルして、ローカルホストのブラウザに変更内容が反映されます。

このスタート状態を終了する方法は、 ctr + c をターミナルで押下し、Yを選択すると終了します。

![image](https://user-images.githubusercontent.com/8575906/149270207-95f6e66d-1a8c-437b-806a-12934b458373.png)


CTR + C 
![image](https://user-images.githubusercontent.com/8575906/149270354-93ee4727-a6cb-4bd4-a213-f37860bf3995.png)

Y
![image](https://user-images.githubusercontent.com/8575906/149270379-9c997a8b-9104-4be2-b54e-3e44e2fa2310.png)

無事、終了しました。　もう一度、npm run start する場合は、ターミナルで　↑　キー　を押下すると、前回や前々回のコマンドが出てくるので、選択してEnterを押下するだけです。








