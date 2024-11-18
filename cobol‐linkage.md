# Programa recebendo parâmetro 
## Usando Linkage
### JCL abaixo
       IDENTIFICATION              DIVISION.   
       PROGRAM-ID.                 PGM002.     
                                               
       DATA                        DIVISION.   
       WORKING-STORAGE             SECTION.    
       LINKAGE                     SECTION.    
       01 PARAMETRO.                           
          05  LK-NOME              PIC  X(20). 
                                               
       PROCEDURE                   DIVISION    
           USING                   PARAMETRO.  
           ACCEPT  LK-NOME.                    
           DISPLAY "Hello " LK-NOME.           
           STOP RUN.                           
**************************** Bottom of Data ********
###  JCL
### Compilar antes
//LABCOB02  JOB ('00'),TSO.&SYSUID,REGION=0M,NOTIFY=&SYSUID,
//          MSGCLASS=T,MSGLEVEL=1,CLASS=A                   
//*---------------------------------------------------------
//JOBLIB    DD DSN=&SYSUID..WORKBOOK.LOADLIB,DISP=SHR       
//*---------------------------------------------------------
//STEP01    EXEC PGM=COBOL002                               
//SYSIN     DD *                                            
VITAL                                                       
//SYSOUT    DD SYSOUT=*                                     
//SYSPRINT  DD SYSOUT=*                                     
//*---------------------------------------------------------
**************************** Bottom of Data ****************


