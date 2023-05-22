クライアント端末における回開発環境

## クライアント開発環境の確認
クライアント端末で開発環境を構築します。

- [ ] GitHub Codespaces、Windows (WSL を利用)、MacOS/Ubuntu のクライアント端末
   - Windows の場合、**Ubuntu 22.04 (Windows Subsystem for Linux)** を利用すること
- [ ] 統合開発環境/エディタ
   - [Visual Studio Code](https://code.visualstudio.com/) を推奨
- [ ] [Docker Desktop](https://www.docker.com/products/docker-desktop/) (もしくは [Rancher Desktop](https://rancherdesktop.io/)
 などの代替品)
- [ ] インターネット接続
    - コードのダウンロード、Python/Javascript やそのライブラリのダウンロードに利用
- [ ] ブラウザ
    - Microsoft Edge もしくは Google Chrome
- [ ] [Git クライアント](https://git-scm.com/downloads)
- [ ] GitHub アカウント
- [ ] ソフトウェア群 (Python、Node.js、Azure CLI)
   - GitHub Codespaces の場合
      - 必要なソフトウェアは Dockerfile の内容に従ってインストールされます。

   - Windows の場合
      - Visual Studio Code Dev Container を利用するため、必要なソフトウェアは Dockerfile の内容に従ってインストールされます。
      - Docker が利用できない場合は、以下をマニュアルで Ubuntu 22.04 (Windows Subsystem for Linux) 上にインストールしてください。
         - Python (3.9 以上)
         - Node.js (16.20 以上)
         - Azure CLI (4.28.1 以上)

   - MacOS/Ubuntu の場合
      - Visual Studio Code Dev Container を利用するため、必要なソフトウェアは Dockerfile の内容に従ってインストールされます。
      - Docker が利用できない場合は、以下をマニュアルでインストールしてください。
         - Python (3.9 以上)
         - Node.js (16.20 以上)
         - Azure CLI (4.28.1 以上)


## Azure 環境の確認
- Azure OpenAI Service 利用申請
   - Azure OpenAI Service を利用するためには、事前に利用申請を行い、Microsoft より承諾を得る必要があります。
   - 申請フォーム : [Request Access to Azure OpenAI Service](https://aka.ms/oai/access)
- Azure 権限
   - Azure Subscription の共同管理者
   - Azure Active Directory のアプリケーションの登録 & そのアプリケーションへのロール割り当て可能な権限

<br/>