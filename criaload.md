# JCL para cria LOADLIB
## RECFM=U, LRECL=0
//CRIALOAD JOB ('00'),TSO.&SYSUID,NOTIFY=&SYSUID,                
//         MSGCLASS=T,MSGLEVEL=(1,1),CLASS=A,REGION=0M           
//MEUDSN   EXEC PGM=IEFBR14                                      
//SYSPRINT DD SYSOUT=*                                           
//SYSOUT   DD SYSOUT=*                                           
//ARQUIVO  DD DSN=&SYSUID..WORKBOOK.LOADLIB,                     
//   DISP=(,CATLG,DELETE),DSNTYPE=LIBRARY,SPACE=(CYL,(10,10,10)),
//   UNIT=TESTDA,DCB=(RECFM=U,LRECL=0,BLKSIZE=32760)             