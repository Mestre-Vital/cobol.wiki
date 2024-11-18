# JCL para criar LIB, PO, Fontes
## LRECL=80, FB
### Para guardar fontes COBOL
//CRIARQPO JOB (CRIARPO),TSO.&SYSUID,CLASS=A,REGION=200M,             
//         MSGCLASS=X,MSGLEVEL=(1,1),NOTIFY=&SYSUID                   
//* ------------------------------------------------------------------*    6                                           
//* CRIA ARQUIVO PARTICIONADO LIBRARY TIPO PDSE PARA FONTES           
//* ------------------------------------------------------------------*
//*                                                                   
//STEP1    EXEC PGM=IEFBR14                                           
//SYSPRINT DD SYSOUT=*                                                
//SYSIN    DD DSN=&SYSUID..COBOL.FONTES,UNIT=SYSDA,                   
//         DISP=(,CATLG,DELETE),                                      
//         DSNTYPE=LIBRARY,                                           
//         SPACE=(TRK,(10,10,10)),                                    
//         DCB=(RECFM=FB,LRECL=80,BLKSIZE=27920,DSORG=PO)             
//*                                                                   