# Dicas Cobol Data Division  
## Areas de leitura e gravação  
### Variáveis  
----+----1----+----2----+----3----+----4----+----5----+----6----+----7--
       DATA                        DIVISION.           
       FILE                        SECTION.            
       FD  ARQ01 
           RECORDING MODE IS  F
           BLOCK CONTAINS 0 CHARACTERS 
           RECORD CONTAINS   80.                       
       01  REG01                   PIC X(80).
                  
       FD  ARQ02
           RECORDING MODE IS  F
           BLOCK CONTAINS 0 CHARACTERS
           RECORD CONTAINS   90.                       
       01  REG02                   PIC X(90).
              
       WORKING-STORAGE             SECTION.            
       01  FILLER.                                     
           05  WK-REG01            PIC  X(80).         
           05  WK-REG02            PIC  X(90).         
           05  FILLER              REDEFINES  WK-REG02.
               10  REG02-NUM       PIC  9(05).         
               10  REG02-PARM      PIC  X(05).         
               10  REG02-LIT       PIC  X(80).                    
        
           05  WK-FIM-ARQ01        PIC  X(01)  VALUE  'N'.        
               88  FIM-ARQ01       VALUE 'S'.                     
           05  WK-LIDOS            PIC  9(05)  COMP-3  VALUE ZERO.
        
       LINKAGE                     SECTION.                       
       01  PARAMETRO.                                             
           05 LK-NOME              PIC  X(05).
       

      * Na seção de arquivos a FD (file description) as informações 
      * para I/O, as mesmas do DSN no JCL
      * BLOCK CONTAINS 0 CHARACTERS informa no JCL BLKSIZE
      *
      * ARQ01 e ARQ02 são os mesmos da ENVIRONMENT DIVISION.
      * O agente de I/O vai usar essa areas para leitura e gravacao 
      * Na leitura os registros vão para as areas da WORKING-STORAGE
      *
      * Na Working(WK) as variáveis necessárias para o processamento
      * Areas da leitura/gravacao, intermediarias, calculos,...
      *
      * Na Linkage(LK) as variáveis que são passadas por parâmetros
      * Que podem ser de outro pgm chamador ou de um JCL(SYSIN)
      * Perceba que as declarações terminam com ponto(.) que finaliza
      * Uma sentença.
      * 
      * 01 FILLER. Na margem A, Reserva na WORKING 999.999.999 bytes.
      * em seguida especificar as hierarquias de campos, nível 05
      * 88 usado para validacao de conteudo como campo lógico
      * PICture X=alfa 9=numero zonado. Para calculos comp-3(pack)
      * 