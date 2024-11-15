# JCL com Proc para execução
//HELLO001  JOB ('00'),TSO.&SYSUID,REGION=0M,NOTIFY=&SYSUID,
//          MSGCLASS=T,MSGLEVEL=1,CLASS=A
//*------------------------------------------------------------------*
//JOBLIB    DD DSN=&SYSUID..WORKBOOK.LOADLIB,DISP=SHR
//*------------------------------------------------------------------*
//RODAPROG  PROC MOD=&PROG
//STEP01    EXEC PGM=&MOD
//SYSOUT    DD SYSOUT=*
//SYSPRINT  DD SYSOUT=*
//FIMPROC   PEND
//*------------------------* FIM PROC    *---------------------------*
//RODARPGM  EXEC  RODAPROG,PROG=HELLO01
//*------------------------------------------------------------------*