# Terraform利用のための開発環境構築(AWS)
## １．概要
* SystemsManager SessionManagerのポートフォワーディング接続利用によるEC2(Terraform、code-server)サーバを構築する
* これによりブラウザ版VS Code利用とTerraform実行でAWSリソースの作成ができる開発環境の構築を行う
* コストが抑えられてかつ最低限セキュリティを担保した構成(セキュリティグループ インバウンドルールなし)で構築する
* ただしEC2サーバに接続する際に利用するアクセスキー、シークレットアクセスキー、VS Codeのパスワードが流出した場合、誰でもこの環境にアクセスできるようになるため本環境を利用する場合は自己責任のもと利用することを推奨する

## ２．構成図
![構成図](draw.io/Terraform_AWS_Environment.drawio.svg)

### ２－１．構成図 説明
* デフォルトVPCを利用する(利用するサブネット1つだけ)
* AWS環境では以下環境構築を実施する
  * 自分が所有するアカウントに存在する任意のEC2へSystemsManager SessionManagerのポートフォワーディング接続、切断、再接続が可能なIAMポリシーを作成する
  * 作成したIAMポリシーをアタッチしたTerraform利用ユーザー用IAMユーザーを作成しアクセスキー、シークレットアクセスキーを取得する
  * IAMマネージドポリシー(AmazonSSMManagedInstanceCore)をアタッチしたEC2サーバ用IAMロールを作成しEC2サーバにアタッチする
    * Terraformで構築するリソースに応じてIAMポリシー権限を追加する
  * インバウンドルールなし、アウトバウンドルール全許可で通信ができるEC2サーバ用セキュリティグループを作成する
  * EC2(Terraform、code-server)サーバを作成する
* ローカル環境(Windows 11)では以下環境構築を実施する
  * Session Managerプラグインをインストールする
  * AWS CLIをインストールする
  * SystemsManager SessionManagerのポートフォワーディング接続を行う
  * ブラウザでEC2サーバへアクセス

## ３．各サービスの詳細パラメータと構築手順
* 構成図にも書かれている通り東京リージョンで作成する
![東京リージョン選択画像](README_Image/tokyo_region.png)

### ３－１．IAM
* 事前作業として以下画像の赤枠のボタンを選択しアカウントIDの取得を行う
![AccountID取得画像](README_Image/AccountID_Get.png)

#### ３－１ー１．IAMポリシー作成
* マネジメントコンソールからIAMサービスのポリシーを開き以下画像の赤枠のボタンを選択しIAMポリシー作成を行う
![IAMPolicy作成画像1](README_Image/IAM/IAMPolicy_Create1.png)
* アクセス許可を指定
  * ポリシーエディタ(`JSON`を選択)
  ```
  {
      "Version": "2012-10-17",
      "Statement": [
          {
              "Sid": "StartPortForwardingSession",
              "Effect": "Allow",
              "Action": "ssm:StartSession",
              "Resource": [
                  "arn:aws:ec2:*:アカウントID:instance/*",
                  "arn:aws:ssm:*::document/AWS-StartPortForwardingSession"
              ]
          },
          {
              "Sid": "AllowOpenDataChannel",
              "Effect": "Allow",
              "Action": "ssmmessages:OpenDataChannel",
              "Resource": "arn:aws:ssm:*:アカウントID:session/*"
          },
          {
              "Sid": "SessionManagement",
              "Effect": "Allow",
              "Action": [
                  "ssm:TerminateSession",
                  "ssm:ResumeSession"
              ],
              "Resource": "arn:aws:ssm:*:アカウントID:session/${aws:userid}-*"
          }
      ]
  }
  ```
  * `次へ`を選択
  * 以下参考画像
  ![IAMPolicy作成画像2](README_Image/IAM/IAMPolicy_Create2.png)
* 確認して作成
  * ポリシーの詳細
    * ポリシー名：`Terraform-EC2-User-IAMPolicy`
    * 説明 – オプション：`設定しない`
  * このポリシーで定義されている許可
    * `初期設定のまま`
  * タグを追加
    * `設定しない`
  * `ポリシーの作成`を選択
  * 以下参考画像 
  ![IAMPolicy作成画像3](README_Image/IAM/IAMPolicy_Create3.png)

#### ３－１－２．Terraform利用ユーザー用IAMユーザー作成
* マネジメントコンソールからIAMサービスのIAM ユーザーを開き以下画像の赤枠のボタンを選択しIAMユーザー作成を行う
![IAMユーザ作成画像1](README_Image/IAM/IAMUser_Create1.png)
* ユーザーの詳細を指定
  * ユーザーの詳細
    * ユーザー名：`Terraform-EC2-User`
    * AWS マネジメントコンソールへのユーザーアクセスを提供する - オプション：`無効化`
  * `次へ`を選択
  * 以下参考画像
  ![IAMユーザ作成画像2](README_Image/IAM/IAMUser_Create2.png)
* 許可を設定
  * 許可のオプション
    * `ポリシーを直接アタッチする`
  * 許可ポリシー
    * ポリシー名：`Terraform-EC2-User-IAMPolicy`
  * 許可の境界を設定 - オプション
    * `設定しない`
  * `次へ`を選択
  * 以下参考画像
  ![IAMユーザ作成画像3](README_Image/IAM/IAMUser_Create3.png)
* 確認して作成
  * タグ - オプション
    * `設定しない`
  * `ユーザーの作成`を選択
  * 以下参考画像
  ![IAMユーザ作成画像4](README_Image/IAM/IAMUser_Create4.png)
* 以下画像の赤枠のボタンを選択し作成したIAMユーザーの設定を開く
![IAMユーザ作成画像5](README_Image/IAM/IAMUser_Create5.png)
* 以下画像の赤枠のボタンを選択し作成したIAMユーザーのアクセスキーを作成する
![IAMユーザ作成画像6](README_Image/IAM/IAMUser_Create6.png)
* 主要なベストプラクティスと代替案にアクセスする
  * ユースケース
    * `コマンドラインインターフェイス (CLI)`
  * 確認
    * 上記のレコメンデーションを理解し、アクセスキーを作成します。：`有効化` 
  * `次へ`を選択
  * 以下参考画像
  ![IAMユーザ作成画像7](README_Image/IAM/IAMUser_Create7.png)
* 説明タグを設定 - オプション 
  * 説明タグ値
    * `設定しない`
  * `アクセスキーを作成`を選択
  * 以下参考画像
  ![IAMユーザ作成画像8](README_Image/IAM/IAMUser_Create8.png)
* アクセスキーを取得
  * アクセスキー(絶対に流出しないように気を付けて管理する)
    * アクセスキー：`安全なローカル環境に保管する`
    * シークレットアクセスキー：`安全なローカル環境に保管する`
  * `完了`を選択
  * 以下参考画像
  ![IAMユーザ作成画像9](README_Image/IAM/IAMUser_Create9.png)
* 以下画面が出てきたら`続行`を選択する
![IAMユーザ作成画像10](README_Image/IAM/IAMUser_Create10.png)

#### ３－１－３．EC2サーバ用IAMロール作成
* マネジメントコンソールからIAMサービスのロールを開き以下画像の赤枠のボタンを選択しIAMロール作成を行う
![IAMRole作成画像1](README_Image/IAM/IAMRole_Create1.png)
* 信頼されたエンティティを選択
  * 信頼されたエンティティタイプ
    * `AWS のサービス`
  * ユースケース
    * サービスまたはユースケース：`EC2`
    * ユースケース：`EC2`
  * `次へ`を選択
  * 以下参考画像
  ![IAMRole作成画像2](README_Image/IAM/IAMRole_Create2.png)
* 許可を追加
  * `既存のポリシーを使用`
  * 許可ポリシー
    * ポリシー名：`AmazonSSMManagedInstanceCore`
    * その他、Terraformで構築するリソースに応じてIAMポリシー権限を追加
  * 許可の境界を設定 - オプション
    * `設定しない`
  * `次へ`を選択
  * 以下参考画像
  ![IAMRole作成画像3](README_Image/IAM/IAMRole_Create3.png)
* 名前、確認、および作成
  * ロールの詳細
    * ロール名：`Terraform-EC2-IAMRole`
    * 説明：`初期設定のまま`
  * 信頼ポリシー
    * `初期設定のまま`
  * 許可ポリシーの概要
    * `初期設定のまま`
  * タグを追加
    * `設定しない`
  * `ロールを作成`を選択
  * 以下参考画像
  ![IAMRole作成画像4](README_Image/IAM/IAMRole_Create4.png)

### ３－２．VPC
#### ３－２－１．EC2サーバ用セキュリティグループ作成
* マネジメントコンソールからVPCサービスのセキュリティグループを開き以下画像の赤枠のボタンを選択しセキュリティグループ作成を行う
![SecurityGroup作成画像1](README_Image/VPC/SecurityGroup_Create1.png)
* 基本的な詳細
  * セキュリティグループ名：`Terraform-EC2-SecurityGroup`
  * 説明：`Terraform-EC2-SecurityGroup`
  * VPC：`デフォルトVPC`
* インバウンドルール
  * `設定しない`
* アウトバウンドルール
  * `初期設定のまま`
* タグ - オプション
  * `設定しない`
* 以下参考画像
![SecurityGroup作成画像2](README_Image/VPC/SecurityGroup_Create2.png)

### ３－３．EC2
#### ３－３－１．EC2(Terraform、code-server)サーバ作成
* マネジメントコンソールからEC2サービスを開き以下画像の赤枠のボタンを選択しEC2サーバ作成を行う
![EC2作成画像1](README_Image/EC2/EC2_Create1.png)
* 名前とタグ
  * 名前：`Terraform-EC2`
* アプリケーションおよび OS イメージ (Amazon マシンイメージ)
  * `クイックスタート`を選択
    * `Amazon Linux`
    * Amazon マシンイメージ (AMI)：`Amazon Linux 2023の最新バージョン`
    * アーキテクチャ：`64 ビット (X86)`
* インスタンスタイプ
  * インスタンスタイプ：`t3.medium`
* キーペア (ログイン)
  * キーペア名 - 必須：`キーペアなしで続行 (推奨されません) デフォルト値`
* ネットワーク設定(`編集`を選択)
  * VPC - 必須： `デフォルトVPC`
  * サブネット：`ap-northeast-1aのサブネット`
  * パブリック IP の自動割り当て：`有効化`
  * ファイアウォール (セキュリティグループ)：`既存のセキュリティグループを選択する`
  * 共通のセキュリティグループ：`Terraform-EC2-SecurityGroup`
  * 高度なネットワーク設定：`初期設定のまま`
* ストレージを設定
  * `8`GiB
  * `gp3`
  * ファイルシステム：`なし`
* 高度な詳細
  * IAM インスタンスプロフィール：`Terraform-EC2-IAMRole`
  * 上記以外の設定は`初期設定のまま`
* 以下参考画像
![EC2作成画像2](README_Image/EC2/EC2_Create2.png)
* 以下画像の赤枠のボタンを選択し作成したEC2サーバへ接続しTerraformとcode-serverのインストール作業を行う
![EC2作成画像3](README_Image/EC2/EC2_Create3.png)
* `ウェブブラウザで`を選択
  * 接続方法を選択：`SSM セッションマネージャー`
* `接続`を選択
* 以下参考画像
![EC2作成画像4](README_Image/EC2/EC2_Create4.png)
* `sudo su -`でrootユーザーへスイッチする
* 以下参考画像
![EC2作成画像5](README_Image/EC2/EC2_Create5.png)
* 以下手順書通りに作業を実施する
   * [Terraformとcode-serverのインストール作業](InstallSoftware/EC2)
     * 参考サイト1：[Terraform 公式インストールガイド](https://developer.hashicorp.com/terraform/install)
     * 参考サイト2：[code-server 公式インストールガイド](https://coder.com/docs/code-server/install)

### ３－４．ローカル環境構築(Windows 11)
#### ３－４－１．Session Managerプラグインをインストール
* 以下`Session Managerプラグイン インストーラ`をクリックしインストーラのダウンロードを行う
  * [Session Managerプラグイン インストーラ](https://s3.amazonaws.com/session-manager-downloads/plugin/latest/windows/SessionManagerPluginSetup.exe)
* インストーラを実行しSession Managerプラグインをインストールする
* 以下参考画像
![Session Managerプラグインのインストール画像](README_Image/Local/SessionManagerPlugin_Install.png)
* 参考サイト
  * [Session Managerプラグイン 公式インストールガイド(Windows)](https://docs.aws.amazon.com/ja_jp/systems-manager/latest/userguide/install-plugin-windows.html)


#### ３－４－２．AWS CLIをインストール
* PowerShellを実行してから以下手順書通りに作業を実施する
  * [AWS CLIのインストール作業](InstallSoftware/Windows11)
* 参考サイト
  * [AWS CLI 公式インストールガイド](https://docs.aws.amazon.com/ja_jp/cli/latest/userguide/getting-started-install.html)

#### ３－４－３．SystemsManager SessionManagerのポートフォワーディング接続
* PowerShellを実行してから以下コマンドを実行する

```
# ポートフォワーディング接続(<i-xxx>はEC2サーバのインスタンスID名)
aws ssm start-session --target <i-xxx> --document-name AWS-StartPortForwardingSession --parameters portNumber=8080,localPortNumber=8080
```

* 以下参考画像
![ポートフォワーディング接続画像](README_Image/Local/SessionManager_PortForwardingSession.png)

#### ３－４－４．ブラウザでEC2サーバへアクセス
* ブラウザで`http://localhost:8080`にアクセスする
* [Terraformとcode-serverのインストール作業](InstallSoftware/EC2)で設定したパスワードを入力しログインする
![code-serverアクセス画像1](README_Image/Local/code-server_webpage1.png)
* ログインできるとブラウザ版VS Codeが操作可能になる(Terraformも実行可能)
![code-serverアクセス画像2](README_Image/Local/code-server_webpage2.png)

## ４．補足
### ４－１．code-serverの日本語化について
* 以下画像の赤枠のボタンを選択し検索窓にて`Japanese Language Pack for Visual Studio`を入力する
![code-server日本語化画像1](README_Image/Local/code-server_JapaneseVersion1.png)
* `Install`を選択する
![code-server日本語化画像2](README_Image/Local/code-server_JapaneseVersion2.png)
* 以下画面が出てきたら`Trust Publisher ＆ Install`を選択する
![code-server日本語化画像3](README_Image/Local/code-server_JapaneseVersion3.png)
* `Ctrl` + `Shift` + `P`を押して検索窓で`Configure Display Language`を入力する
![code-server日本語化画像4](README_Image/Local/code-server_JapaneseVersion4.png)
* `日本語`を選択する
![code-server日本語化画像5](README_Image/Local/code-server_JapaneseVersion5.png)
* `Restart`を選択する
![code-server日本語化画像6](README_Image/Local/code-server_JapaneseVersion6.png)
* 日本語化されていることを確認する
![code-server日本語化画像7](README_Image/Local/code-server_JapaneseVersion7.png)
