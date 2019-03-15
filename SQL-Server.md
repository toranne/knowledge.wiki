サンプル db_nameに接続し、script.sqlを実行し、処理結果をscript.logファイルに出力する。

sqlcmd -U "sa" -P "password" -S "localhost" -d db_name -i script.sql -o script.log

 BEGIN TRAN
--     SELECT * FROM [XXXXXXXXXXXX].[dbo].[YYYYYYYYY] WITH(updlock)
--    SELECT * FROM [XXXXXXXXXXXX].[dbo].[YYYYYYYYY] WITH(TABLOCKX)
    SELECT * FROM [XXXXXXXXXXXX].[dbo].[YYYYYYYYY] WITH(updlock,NOWAIT)
    WAITFOR DELAY '00:00:45'  --任意の時間スリープ。
  COMMIT TRAN