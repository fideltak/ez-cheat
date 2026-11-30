[English](./README.md)

# AIE内蔵Keycloakとのフェデレーション
AIEに内蔵されるKeycloakはサポートの観点から設定変更ができません。
しかし、アプリケーションやサービスによってはAIEのSSOを利用したい場合があります。
この[Keycloak Service Provider Interface](https://www.keycloak.org/docs/latest/server_development/index.html#_providers)(SPI)は変更を加えることなくAIE内蔵のKeycloakと自身で作成したKeycloakを接続するときに利用できます。

## 構造と流れ

```text
+-----------------------------------------+
|                 HPE SSO                 |
+-----------------------------------------+
                    |
                    | OIDC
                    v
+-----------------------------------------+
|         in-box AIE Keycloak             |
|                                         |
|                                         |
|  - User Authentication                  |
|  - ID Token Issuance                    |
+-----------------------------------------+
                    |
                    | OIDC
                    v
+-----------------------------------------+
|          OAuth2 Proxy                   |
|                                         |
|  - SSO Session Management               |
|  - Upstream ID Token Acquisition        |
+-----------------------------------------+
                    |
                    | Upstream ID Token
                    v
+-----------------------------------------+
|          Istio Ingress Gateway          |
|                                         |
|  - AuthorizationPolicy (CUSTOM)         |
|  - External Authentication              |
|  - Authorization Header Injection       |
+-----------------------------------------+
                    |
                    | Authorization: Bearer JWT
                    v
+-----------------------------------------+
|        Downstream YOUR Keycloak         |
|                                         |
|  +-----------------------------------+  |
|  | PCAI Downstream Authenticator SPI |  |
|  |                                   |  |
|  | - JWT Validation                  |  |
|  | - Issuer / Subject Matching       |  |
|  | - Automatic User Registration     |  |
|  | - User Attribute Synchronization  |  |
|  +-----------------------------------+  |
|                                         |
|  +-----------------------------------+  |
|  | Native Keycloak Functions         |  |
|  |                                   |  |
|  | - User Management                 |  |
|  | - Group Management                |  |
|  | - Role Management                 |  |
|  | - OIDC Client Management          |  |
|  | - Downstream Token Issuance       |  |
|  +-----------------------------------+  |
|                                         |
|          PostgreSQL (CNPG)              |
+-----------------------------------------+
                    |
                    | Standard OIDC
                    | ID Token / Access Token
                    | Groups / Roles
                    |
        +-----------+-----------+
        |           |           |
        v           v           v
   +--------+  +---------+  +---------+
   |  App01 |  |   App02 |  |  App03  |
   +--------+  +---------+  +---------+
```


```
Browser
  |
  | 1. Click SSO Login
  v
Application
  |
  | 2. Redirect to Downstream your Keycloak
  v
Istio Ingress Gateway
  |
  | 3. External Auth via AuthorizationPolicy
  v
Existing OAuth2 Proxy
  |
  | 4. Authenticate or Reuse SSO Session
  v
Upstream in-box Keycloak
  |
  | 5. Issue Upstream ID Token
  v
Existing OAuth2 Proxy
  |
  | 6. Return Upstream ID Token
  v
Istio Ingress Gateway
  |
  | 7. Inject Authorization Header
  v
Downstream your Keycloak
  |
  | 8. Execute This Custom Authenticator SPI
  |    - Validate Upstream JWT
  |    - Find or Register User
  |    - Synchronize User Attributes
  |
  | 9. Issue Authorization Code
  v
Browser
  |
  | 10. Redirect to Application Callback
  v
Application
  |
  | 11. Exchange Code for Tokens
  v
Downstream Keycloak
  |
  | 12. Issue Downstream Tokens
  |     with Local Groups and Roles
  v
Application
  |
  | 13. Evaluate Groups and Roles
  v
Login Completed
```

## セットアップ
まずはこのGitHubを自身のラップトップ等にクローンして下さい。

### 自身のKeycloakのインストール
このSPI jarをKeycloakに読み込ませるためのconfigmapを作成します。

```bash
cd ez-cheat/pcai/keycloak-federation/k8s-manifests
./create_cm.sh -n keycloak
```

自身のKeycloakのためのDBを作成します。

```bash
kubectl apply -f postgresql.yaml
```

DBが立ち上がるのを待つ間、この[マニフェスト](./k8s-manifests/keycloak.yaml) に記載されているドメインを自身のAIEドメインに変更します。

データベースが立ち上がったことを確認できたら自身のKeycloakを展開します。

```bash
kubectl apply -f keycloak.yaml
```

### レルムの作成
**admin**ユーザーを利用して自身のKeycloakにログインします。パスワードはSecretに保存されています。

```bash
kubectl get -n keycloak secret mykeycloak-initial-admin -o jsonpath={.data.password} |base64 -d
```
パスワードはこの後の手順にも使うのでメモしておきます。

*https://mykeycloak.YOUR_DOMAIN/admin*にアクセスすれば、管理者コンソールにログインできます。


ログイン後、レルムを作成して選択します。

![](pics/realm01.png)

![](pics/realm02.png)

### アトリビュートの追加
このSPIは2つのアトリビュートを利用します。

- upstream_issuer
- upstream_subject
  
このアトリビュートを自身のレルムのユーザープロファイルに追加します。

![](pics/add_profile01.png)

![](pics/add_profile02.png)

### 認証フローの作成
このSPIを利用した認証フローを作成します。

自身のKeycloakコンテナにアクセスします。

```bash
kubectl -n keycloak exec -it mykeycloak-0 -c keycloak -- bash
```

Keycloakにログインするために前のステップでメモしたパスワードを利用します。

```bash
cd /opt/keycloak/bin

./kcadm.sh config credentials \
  --server http://localhost:8080 \
  --realm master \
  --user admin
```

変数として、自身のレルムを**REALM**にフロー名を**FLOW**に設定してください。

```bash
REALM=test
FLOW=pcai-downstream-browser
```

認証フローの作成と設定を行います。

```bash
./kcadm.sh create authentication/flows \
  -r "$REALM" \
  -s alias="$FLOW" \
  -s providerId=basic-flow \
  -s topLevel=true \
  -s builtIn=false

./kcadm.sh create \
  authentication/flows/"$FLOW"/executions/execution \
  -r "$REALM" \
  -s provider=pcai-downstream-authenticator
```

フローIDを取得して**EXEC_ID**に変数として設定してください。

```
./kcadm.sh get \
  authentication/flows/"$FLOW"/executions \
  -r "$REALM"

EXEC_ID=THE_ID_OUTPUT_PREVIOUS_COMMAND
```

SPIの実行を要求するフローをデフォルトのブラウザーフロートして設定します。

```bash
./kcadm.sh update \
  authentication/flows/"$FLOW"/executions \
  -r "$REALM" \
  -n \
  -s id="$EXEC_ID" \
  -s requirement=REQUIRED

./kcadm.sh update realms/"$REALM" \
  -s browserFlow="$FLOW"

```

### ユーザーの登録
このSPIは、自身のKeycloakに一度ログインするとAIE内蔵のKeycloakと同じユーザーを自動で登録します。そのため、ユーザーは以下のURLにアクセスして自身を登録する必要があります。

**https://mykeycloak.YOUR_AIE_DOMAIN/realms/YOUR_REALM/account**.

初期アクセス後、AIE内蔵のKeycloakに登録されているユーザーと同じユーザーが見えます。各種アプリケーションやサービスのSSOのために、自身のKeycloak上でクライアントの作成やグループの作成を行ってください。

![](pics/example01.png)