インポート
bcp [DB_AS_AGGREGATE].[dbo].[M_SGInfo] in E:\Query\M_SGInfo.txt -c -S AGSV-SUZUKIAK -U njk -P njk

サンプル db_nameに接続し、script.sqlを実行し、処理結果をscript.logファイルに出力する。

sqlcmd -U "sa" -P "password" -S "localhost" -d db_name -i script.sql -o script.log

 BEGIN TRAN
--     SELECT * FROM [XXXXXXXXXXXX].[dbo].[YYYYYYYYY] WITH(updlock)
--    SELECT * FROM [XXXXXXXXXXXX].[dbo].[YYYYYYYYY] WITH(TABLOCKX)
    SELECT * FROM [XXXXXXXXXXXX].[dbo].[YYYYYYYYY] WITH(updlock,NOWAIT)
    WAITFOR DELAY '00:00:45'  --任意の時間スリープ。
  COMMIT TRAN

ALTER TABLE YYYYYYYYY WITH NOCHECK ADD CONSTRAINT yyyyyyyy(name) CHECK(zzzzz != 3)

ALTER TABLE T_CloseControl_Close WITH NOCHECK ADD CONSTRAINT test_Constraint CHECK(EmployeeCode != 1234565)

ALTER TABLE XXXXXXXXXXXX dbo].[YYYYYYYYY] DROP CONSTRAINT yyyyyyyy(name) 