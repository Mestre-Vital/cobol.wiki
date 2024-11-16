# JCL passando parâmetro para o COBOL
## Usando o cartão //SYSIN DD *
### O parâmetro vai na linha abaixo do cartão SYSIN
### Verifique se compilação foi executada ok, antes
//JCLPARAM  JOB ('00'),TSO.&SYSUID,REGION=0M,NOTIFY=&SYSUID,          
//          MSGCLASS=T,MSGLEVEL=1,CLASS=A                             
//*------------------------------------------------------------------*
//JOBLIB    DD DSN=&SYSUID..WORKBOOK.LOADLIB,DISP=SHR                 
//*------------------------------------------------------------------*
//STEP01    EXEC PGM=OLAPARAM                                         
//SYSIN     DD *                                                      
VITAL                                                                 
//SYSOUT    DD SYSOUT=*                                               
//SYSPRINT  DD SYSOUT=*                                               
//*------------------------------------------------------------------*