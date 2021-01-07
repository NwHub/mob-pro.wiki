# 参加する事前準備
環境構築で疑問や失敗したなどは、[Issue](https://github.com/NwHub/mob-pro/issues)を上げて貰えば個別対応します。  
Issueを上げるルールとか特にないので、気軽に上げてください。（MacかWindowsくらいは教えて欲しいかも）

## GitHubのアカウント作成
- [【2019年1月現在】GitHubアカウント作成方法](https://qiita.com/okumurakengo/items/848f7177765cf25fcde0)

## Visual Studio Code（VSCode）のインストール

[Visual Studio Code](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)

## パッケージマネージャーのインストール
- **Mac**
  - [Homebrewのインストール](https://qiita.com/zaburo/items/29fe23c1ceb6056109fd)
- **Windows**
  - [windows10のパッケージ管理 scoopをインストールする](https://mebee.info/2019/12/05/post-3931/)

## Node.jsのインストール
### 注意
**現在(2021/01)はLST（Long Term Support）版が14.xのため14系の最新を使用してください!**
- **Mac**
  - [MacにNode.jsをnodebrewでインストールして環境構築【決定版】](https://qiita.com/7110/items/efe0be1be11bed1db143)
  - `vim`の使い方がわからない人は次のコマンドでも代用できます。
    - zshの場合 `echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.zprofile`
    - bashの場合 `echo 'export PATH=$HOME/.nodebrew/current/bin:$PATH' >> ~/.bash_profile`

- **Windows**
  - [windows10 scoopを使ってnode.jsをインストールする](https://mebee.info/2020/04/20/post-10056/)

### gitをインストール

- Mac

``` shell
brew install git
```

- Windows

``` shell
scoop install git
```

### Yarnをインストール

- Mac

``` shell
brew install yarn
```

- Windows

``` shell
scoop install yarn
```

