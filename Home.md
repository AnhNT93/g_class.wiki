### 対象:
どんな人でもITに興味があったら、このサイトが使われます。
### 目的:
* IT の知識を広がる 
* 自分の知識を検索する
* コミュニケーションが便利になる
 
### 機能:
* IT語彙をべんきょうする
* ITをテストする
* 質問を聞いて、答えことができる

### [データベース定義](https://github.com/TouanAin/g_class/wiki/%E3%83%87%E3%83%BC%E3%82%BF%E3%83%99%E3%83%BC%E3%82%B9%E5%AE%9A%E7%BE%A9):
####User:

|カラム名|物理名|型|NULL|初期値|インデックス|
|---|---|----|---|---|---|
|ID|id|int|Not null|||
|Eメール|Email|varchar(256)|Not null|||
|encrypted_password|encrypted_password|varchar(256)|Not null|||
|reset_password_token|reset_password_token|varchar(256)||||
|reset_password_sent_at|reset_password_sent_at|date|||
|remember_created_at|remember_created_at|date||||
|sign_in_count|sign_in_count|int|Not null||
|current_sign_in_at|current_sign_in_at|date||||
|last_sign_in_at|last_sign_in_at|date||||
|current_sign_in_ip|current_sign_in_ip|varchar(15)||||
|last_sign_in_ip|last_sign_in_ip|varchar(256)||||
|created_at|created_at|date|Not null|||
|updated_at|updated_at|date|Not null|||
####UserLog:
|カラム名|物理名|型|NULL|初期値|インデックス|
|---|---|----|---|---|---|
|ID|id|int|Not null|||
|User_id|User_id|int||||
|Log_data|Log_data|int||||
|Created_at|Created_at|Date|Not null|||
|Updated_at|Updated_at|Date|Not null|||