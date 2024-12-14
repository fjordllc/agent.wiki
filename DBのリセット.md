supabaseのローカル環境を停止する。

```console
npx supabase stop
```

volumeを全部削除する。

```console
docker volume rm supabase_config_agent supabase_db_agent supabase_storage_agent supabase_inbucket_agent
```

supabaseのローカル環境をスタートする。
（DBが無いのでmigrationとseedが自動的に動く）

```console
npx supabase start
```