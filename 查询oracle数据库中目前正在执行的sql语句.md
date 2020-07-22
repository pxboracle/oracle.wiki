select c.spid,
       a.sid,
       a.serial#,
       a.p1,
       a.p1raw,
       a.p2,
       a.event,
       a.last_call_et real_time,
       b.sql_text,
       b.sql_fulltext,
       b.sql_id,
       a.prev_sql_id,
       a.program,
       a.machine,
       round(b.cpu_time / greatest(executions, 1)) cpu_time,
       round(b.buffer_gets / greatest(executions, 1)) buffer_gets,
       round(b.disk_reads / greatest(executions, 1)) disk_reads,
       round(b.elapsed_time / greatest(executions, 1) / 1000000) elapsed_time,
       b.executions,
       a.status,
       b.last_active_time,
       b.FIRST_LOAD_TIME,
       'alter system kill session ' || '''' || a.sid || ',' || a.serial# || '''' || ';'
  from v$session a, v$sql b, v$process c
 where a.wait_class <> 'Idle'
   and a.sql_id = b.sql_id(+)
   and a.paddr = c.addr
   and a.sql_child_number = b.child_number
 order by last_call_et desc;
