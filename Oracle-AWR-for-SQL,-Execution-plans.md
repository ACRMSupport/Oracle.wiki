******************************************По SQL_ID через display_cursor****************************************
select * 
from table(dbms_xplan.display_cursor('SQL_ID',null,'ALL'));
*****************************************************************************************************************

******************************************По SQL_ID через display_awr********************************************
select * 
from table(dbms_xplan.display_awr('SQL_ID',null,null,'ALL'));
*****************************************************************************************************************
******************************************По dba_hist_sql_plan через plan_hash_value*****************************
select * from dba_hist_sql_plan where plan_hash_value='3878969341';
*****************************************************************************************************************
******************************************Через explain plan for*************************************************
explain plan for
select *
from customers_obe
where country_id = 'US' and cust_state_province = 'CA';
select plan_table_output
from table(dbms_xplan.display('plan_table',null,'ALL'));
*****************************************************************************************************************
*******************************************REPORT_SQL_DETAIL*****************************************************
SET LONG 1000000
SET LONGCHUNKSIZE 1000000
SET LINESIZE 1000
SET PAGESIZE 0
SET TRIM ON
SET TRIMSPOOL ON
SET ECHO OFF
SET FEEDBACK OFF

SPOOL /host/report_sql_detail.htm
SELECT DBMS_SQLTUNE.report_sql_detail(
  sql_id       => '526mvccm5nfy4',
  type         => 'ACTIVE',
  report_level => 'ALL') AS report
FROM dual;
SPOOL OFF
*****************************************************************************************************************
*******************************************AWR for sql_id by snapshots*******************************************
select * from table (dbms_workload_repository.awr_sql_report_text
(&v_db_id, &v_inst_num, :b_snap_id, :e_snap_id, '&v_sql_id'));
*****************************************************************************************************************
*******************************************awr_sql_report_text***************************************************
select * from table (dbms_workload_repository.awr_sql_report_text
(1692970157, 1, 1230, 1231));
*****************************************************************************************************************
*******************************************AWR for sql_id********************************************************
SELECT plan_table_output FROM TABLE (dbms_xplan.display_awr('&sqlid'));
*****************************************************************************************************************
*******************************************Узнать снапшоты по sql_id*********************************************
SELECT stats.snap_id,
  snaps.startup_time snap_time,
  stats.sql_id,
  stats.plan_hash_value
FROM dba_hist_sqlstat stats,
  dba_hist_snapshot snaps
WHERE stats.snap_id=snaps.snap_id
AND stats.sql_id   ='a2m2ffdby9vgn'
ORDER BY stats.snap_id;
*************************************************************************лала может никто и не заметит******************