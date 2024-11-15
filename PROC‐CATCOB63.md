# Proc para compilação e linkedição COBOL
## A proc será acionada ao final da proc
### A proc receberá como parâmetro o programa 
//CATCOB63  JOB    ('00'),TSO.&SYSUID,NOTIFY=&SYSUID,                   00010001
//          MSGCLASS=T,MSGLEVEL=1,CLASS=A,REGION=0M                     00020000
//*------------------------------------------------------------------*  00030000
//* ESSA PROC RECEBE COMO PARAMETRO SEU PROGRAMA - NA ULTIMA LINHA      00040002
//* COMPILA E LINKEDITA PROGRAMA COBOL BATCH VERSAO 6.3 (VITAL)         00040002
//*------------------------------------------------------------------*  00050000
//COMPCOB PROC MOD=&PROG,                                               00060006
//        DSN='&SYSUID.WORKBOOK.COBOL',                                 00070004
//        COPY='&SYSUID.WORKBOOK.COPY',                                 00070004
//        LIB='&SYSUID.WORKBOOK.LOADLIB'                                00080003
//*------------------------------------------------------------------*  00090000
//*------------------------IMPORTANTE--------------------------------*  00091001
//* DEVIDO A MUDANCAS NO COMPILADOR O ARQUIVO DE LIB DEVE ESTAR NO   *  00092001
//* FORMATO PDSE, CASO CONTRARIO ABENDARA POR ERRO DE ALOCACAO       *  00092101
//*------------------------------------------------------------------*  00093001
//*------------------------------------------------------------------*  00094001
//COB    EXEC PGM=IGYCRCTL,REGION=2M,PARM=('BUFSIZE(32760)',LIB,NOOPT,  00100000
//       'FLAG(I,W)',RENT,LIST,'ARITH(EXTEND)',SSRANGE)                 00110004
//STEPLIB  DD DISP=SHR,DSN=IGY630.SIGYCOMP                              00120000
//SYSLIB   DD DSN=&DSN,DISP=SHR                                         00130000
//         DD DSN=&COPY,DISP=SHR                                        00140000
//         DD DSN=CEE.SCEESAMP,DISP=SHR                                 00140000
//SYSPRINT DD SYSOUT=*                                                  00150000
//SYSIN    DD DSN=&DSN(&MOD),                                           00160000
//         DISP=SHR                                                     00160000
//SYSLIN   DD DSN=&&LOADSET,                                            00170000
//         UNIT=SYSDA,SPACE=(180,(250,100)),DISP=(MOD,PASS)             00180000
//SYSUT1   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00190000
//SYSUT2   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00200000
//SYSUT3   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00210000
//SYSUT4   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00220000
//SYSUT5   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00230000
//SYSUT6   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00240000
//SYSUT7   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00250000
//SYSUT8   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00260000
//SYSUT9   DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00270000
//SYSUT10  DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00280000
//SYSUT11  DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00290000
//SYSUT12  DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00300000
//SYSUT13  DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00310000
//SYSUT14  DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00320000
//SYSUT15  DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00330000
//SYSMDECK DD  UNIT=SYSALLDA,SPACE=(CYL,(1,1)),VOL=(,,,1)               00340000
//*                                                                     00350000
//********************************************************************  00360000
//LKED   EXEC PGM=IEWL,                                                 00370000
//       PARM='XREF,RENT',COND=(5,LT,COB)                               00380000
//SYSLIB   DD DSN=CEE.SCEELKED,DISP=SHR                                 00390000
//         DD DSN=SYS1.LINKLIB,DISP=SHR                                 00400000
//         DD DSN=&LIB,DISP=SHR                                         00410000
//SYSLMOD  DD DSN=&LIB(&MOD),                                           00420000
//         DISP=SHR                                                     00420000
//SYSUT1   DD UNIT=SYSDA,DCB=BLKSIZE=1024,                              00430000
//         SPACE=(1024,(200,20))                                        00440000
//SYSPRINT DD SYSOUT=A                                                  00450000
//SYSLIN   DD DSN=&&LOADSET,                                            00460000
//         DISP=(OLD,DELETE)                                            00460000
//FIMPROC  PEND                                                         00470000
//*-------| FIM |-----* O CARTAO PEND FINALIZA A PROC --------------*   00500000
//*=================================================================    00480000
//*------> ACIONA PROC E PASSA O PROG QUE VAI COMPILAR  <-----------*   00481000
//*CATCOB   EXEC COMPCOB,PROG=HELLO01  /* JA COMPILADO                  00490000
//*CATCOB   EXEC COMPCOB,PROG=HELLO02  /* JA COMPILADO                  00490000
//*CATCOB   EXEC COMPCOB,PROG=LAB01    /* JA COMPILADO                  00490000
//*CATCOB   EXEC COMPCOB,PROG=LAB02    /* JA COMPILADO                  00490000
//CATCOB    EXEC COMPCOB,PROG=MEUPROG  /* PROXIMO PRA COMPILAR          00490000
//*----------------------     |SEUPROG ACIMA ------------------------*  00500000
//* <-- AO COLOCAR ASTERISCO NA COLUNA 3 VIRA COMENTARIO ------------*  00500000
//* <-- E SERAO IGNORADOS PELO JES QUE VALIDA OS JCLS   -------------*  00500000
