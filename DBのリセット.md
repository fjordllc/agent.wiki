## supabase のコマンドで消す方法

```console
npx supabase db reset
```

## docker の volume を消す方法

supabaseのローカル環境を停止する。

```console
npx supabase stop
```

volumeを全部削除する。

```console
docker volume rm supabase_config_agent supabase_db_agent supabase_storage_agent supabase_inbucket_agent
```

Docker Desktopで削除してもOK

![image](https://github.com/user-attachments/assets/01938121-2f0b-4a09-a9b1-c503c2fc1f9d)

supabaseのローカル環境をスタートする。
（DBが無いのでmigrationとseedが自動的に動く）

```console
npx supabase start
```


