このページではLinux上でActiveDirectory認証を使ったSubversionサーバーを構築した時に起きた注意点とその解決方法について記述しています。
(使用OS: RockyLinux10.2 構築時期: 2026年11月)

### Linuxサーバーのセットアップ
パッケージをインストールします。RockyLinuxなのでdnfコマンドを使用(コマンドはOSに合わせて適宜変える必要があり)。

    sudo dnf -y install httpd httpd-devel openssl mod_ssl                # Apache
    sudo dnf -y install subversion mod_dav_svn                           # Subversion
    sudo dnf -y install subversion_tools python-devel python-subversion  # Commit-mail for subversion
    sudo dnf -y install krb5-workstation samba oddjob oddjobmkhomedir    # samba+winbind
    sudo dnf -y install samba-winbind-clients samba-tools                # samba+winbind
    sudo dnf -y install redhat-rpm-config                                # build for mod_auth_ntlm_winbind

***
### ApacheとSubversionの設定

**一般的なApacheとSubversionのセットアップについては割愛し、**  
**セキュリティ制限の問題を回避するために必要な設定のみ記述しています。**

**apache** ユーザーを **wbpriv** グループに加入  

    usermod -aG wbpriv apache

(winbind(ActiveDirectory連携)にアクセスするためにはwbprivグループに加入している必要があるため)

**/etc/systemd/system/httpd.service.d/override.conf** に以下の2行を追加する  
( **[Service]** セクションが既にある場合はその下に2行目を追加)

    [Service]
    RestrictSUIDSGID=no
(Apacheの標準設定ではSUIDとSGIDの変更を禁止しているが、subversionではSGIDの設定が必要なため)  

**Subversionでコミットメールを送るための権限付与**
(ActiveDirectory連携には関係ないが)

Apacheからsmtpサーバーにアクセスする権限
 
    setsebool -P httpd_can_sendmail on

hooksにあるスクリプトの実行権限

    semanage fcontext -a -t bin_t '/var/svn/.+/hooks(/.*)?'

(本来 **bin_t** ではなく **httpd_sys_script_exec_t** でいいはずだがうまく動かなかったので)

***
### ActiveDirectory連携のセットアップ
SAMBAを使用してActiveDirectoryに登録されているユーザーでこのサーバーにアクセスできるようにする。  
下記のサーバー設定例では

* ドメイン名: **YOURDOMAIN.LOCAL**
* ワークグループ名: **YOURDOMAIN**
* ドメインコントローラー: **dc1.yourdomain.local**

として記述しているので適宜自分の環境に合わせて書き換えること

**/etc/samba/smb.conf** の **[globals]** セクションに以下の設定を追加・変更する  

    [globals]
        kerberos method = secrets and keytab
        workgroup = YOURDOMAIN
        realm = YOURDOMAIN.LOCAL
        security = ads
        idmap config * : backend = tdb
        idmap config * : range = 10000000-19999999
        idmap config MAIN : backend = ids
        idmap config MAIN : range = 10000-9999999
        template shell = /bin/bash
        template homedir = /home/%U
        winbind enum groups = Yes
        winbind enum users = Yes
        winbind use default domain = yes
        obey pam restrictions = yes
        dos charset = CP932
        unix charset = UTF-8
    
        passdb backend = tdbsam

**/etc/krb5.conf** の **default_realm** の行と **[realms]** セクションを変更する

        default_realm = YOURDOMAIN.LOCAL
    
    [realms]
    YOURDOMAIN.LOCAL = {
        kdc = dc1.yourdomain.local
        admin_server = dc1.yourdomain.local
    }

設定ファイルを変更したら以下のコマンドで ActiveDirectory にこのサーバーを登録する。  
ここでは管理者ユーザーを **Administrator** としているが、環境によっては別のドメインユーザーを管理者として使っているかもしれないのでネットワーク管理者に確認すること。

    net ads join -U Administrator

ドメインのAdministratorユーザーのパスワードを求められるので入力する。  
登録完了まで数分待たされることもあるので気長に待つこと。  
成功したら以下のコマンドを実行してSambaを起動する。

    sudo authselect select winbind --force
    sudo authselect enable-feature with-mkhomedir
    sudo systemctl enable --now oddjobd
    sudo systemctl enable --now smb
    sudo systemctl enable --now winbind

### mod_auth_ntlm_winbind のビルドとインストール

このプロジェクトのソースをcloneし、cloneしたディレクトリにて以下のコマンドを実行すると **mod_auth_ntlm_winbind** がインストールされる。

    autoconf
    ./configure
    make
    sudo make install
    setsebool -P allow_httpd_mod_auth_ntlm_winbind on
    chown root:apache /var/lib/samba/winbindd_privileged

インストールされた **mod_auth_ntlm_winbind** をApacheで有効にするために  
**/etc/httpd/conf.modules.d/00-base.conf** に以下の1行を追加する

    LoadModule auth_ntlm_winbind_module modules/mod_auth_ntlm_winbind.so

登録したら、Apacheを再起動する

    sudo systemctl restart smb winbind httpd

***
### Apacheで公開するsubversionディレクトリの設定
* **/var/svn** の下に subversionのリポジトリを複数登録していて全てhttpでアクセス可能にするものとする
* リポジトリ **/var/svn/REPOS** にアクセスするURLは **http\://server/svn/REPOS** とする

**/etc/httpd/conf.d/subversion.conf** というファイルを作って以下を記載するものとする

    KeepAlive On
    MaxKeepAliveRequests 100
    KeepAliveTimeout 120
    Timeout 600
    <Location /svn>
       DAV svn
       SVNParentPath /var/svn
       SVNPathAuthz off
       NTLMAuth on
       AuthType NTLM
       AuthName "NTLM Authentication"
       NTLMAuthHelper "/usr/bin/ntlm_auth --helper-protocol=squid-2.5-ntlmssp"
       NTLMBasicAuthoritative  On
       Require valid-user
    </Location>

注目点: **認証回数を減らすために `KeepAlive On` `SVNPathAuthz off` を設定している**