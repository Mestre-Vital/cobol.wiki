# Programa COBOL recebendo parâmetro
## O parâmetro será informado no JCL
### O JCL com SYSIN DD *
       IDENTIFICATION              DIVISION.  
       PROGRAM-ID.                 OLAPARAM.  
                                              
       DATA                        DIVISION.  
       WORKING-STORAGE             SECTION.   
       01  FILLER.                            
           05  WK-PARAM-NOME       PIC  X(32).
                                              
       PROCEDURE                   DIVISION.  
           DISPLAY "Informe seu nome: "       
           ACCEPT  WK-PARAM-NOME.             
           DISPLAY "Hello " WK-PARAM-NOME.    
           STOP RUN.
