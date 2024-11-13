# Novo CNPJ passa aceitar letras(A até Z) para ampliar a quantidade de empresas e filiais.
## A nova rotina de cálculo considera, na tabela ASCII,  o sequencial/decimal de cada letra para transformar em números.
### Por fim, aplica o modulo 11.
       IDENTIFICATION              DIVISION.
       PROGRAM-ID.                 CNPJNOVO.
       AUTHOR.                     VITAL.
       DATE-WRITTEN.               10/11/20224.
       DATE-COMPILED.              10/11/2024
      *
       ENVIRONMENT                 DIVISION.
       CONFIGURATION SECTION.
       SPECIAL-NAMES.
           DECIMAL-POINT           IS  COMMA.
		   ALPHABET alphabet-name-1 IS  ASCII.
      * 
       DATA                        DIVISION.
       WORKING-STORAGE SECTION.
       01  FILLER.
	     05 CNPJ12               PIC  X(12).
           05 CNPJ1                REDEFINES  CNPJ12
		                       PIC  X(1)  OCCURS  12.
           05 CNPJ-BASE            REDEFINES  CNPJ12.
              10  BASE-1           PIC  X(2).
              10  BASE-2           PIC  X(3).
              10  BASE-3           PIC  X(3).
              10  ORDEM            PIC  X(4).

           05 X1                   PIC  X(1).
              88  ZERO-A-NOVE                 VALUE "0" THROUGH  "9".
              88  A-ATE-Z                     VALUE "A"  THROUGH "Z".
	     05 SOMA                 PIC  9(5) COMP-3.
           05 NUMERO               PIC  9(2).
           05 POSICAO              PIC  9(2).
           05 TAMANHO              PIC  9(2).
           05 RESTO                PIC  9(2).
           05 CONTA-PESO           PIC  9(2).
           66 IPESO                RENAMES  CONTA-PESO.
       01  FILLER.
           05 DV1                  PIC  9(1).
           05 DV2                  PIC  9(1).
		   05 CNPJ14               PIC  9(2)
			                       OCCURS  14.
           05 DV                   PIC  9(2).
           05 PESOS-X              PIC  X(13)  VALUE '2345678923456'.
		   05 PESO                 REDEFINES  PESOS-X
                                   PIC  9(1)                                   
                                   OCCURS  13.
           05 CNPJ-D               PIC  X(32).
      *
       PROCEDURE                   DIVISION.
           DISPLAY "Digite os 12 primeiros digitos do CNPJ : "
           ACCEPT CNPJ12
           MOVE 0                  TO  CONTA-PESO.
***********************************************************************
*******    Converte  letras para numero e calcula DV1
***********************************************************************
           PERFORM                 VARYING  POSICAO
                                   FROM 12  BY  -1
                                   UNTIL  POSICAO = 0
				MOVE  CNPJ1(Posicao) TO X1
                IF  ZERO-A-NOVE              
                    MOVE  X1       TO  CNPJ14(POSICAO)
                ELSE
                    IF  A-ATE-Z
************************************************************************
*********  Trata letras - atribui o sequencial/decimal da tabela ASCII
************************************************************************
                        EVALUATE  X1
                            WHEN  'A'
                               MOVE  65  TO  CNPJ14(POSICAO)
                            WHEN  'B'
                               MOVE  66  TO  CNPJ14(POSICAO)
                            WHEN  'C'
                               MOVE  67  TO  CNPJ14(POSICAO)
                            WHEN  'D'
                               MOVE  68  TO  CNPJ14(POSICAO)
                            WHEN  'E'
                               MOVE  69  TO  CNPJ14(POSICAO)
                            WHEN  'F'
                               MOVE  70  TO  CNPJ14(POSICAO)
                            WHEN  'G'
                               MOVE  71  TO  CNPJ14(POSICAO)
                            WHEN  'H'
                               MOVE  72  TO  CNPJ14(POSICAO)
                            WHEN  'I'
                               MOVE  73  TO  CNPJ14(POSICAO)
                            WHEN  'J'
                               MOVE  74  TO  CNPJ14(POSICAO)
                            WHEN  'K'
                               MOVE  75  TO  CNPJ14(POSICAO)
                            WHEN  'L'
                               MOVE  76  TO  CNPJ14(POSICAO)
                            WHEN  'M'
                               MOVE  77  TO  CNPJ14(POSICAO)
                            WHEN  'N'
                               MOVE  78  TO  CNPJ14(POSICAO)
                            WHEN  'O'
                               MOVE  79  TO  CNPJ14(POSICAO)
                            WHEN  'P'
                              MOVE  80   TO  CNPJ14(POSICAO)
                            WHEN  'Q'
                               MOVE  81  TO  CNPJ14(POSICAO)
                            WHEN  'R'
                               MOVE  82  TO  CNPJ14(POSICAO)
                            WHEN  'S'
                               MOVE  83  TO  CNPJ14(POSICAO)
                            WHEN  'T'
                               MOVE  84  TO  CNPJ14(POSICAO)
                            WHEN  'U'
                               MOVE  85  TO  CNPJ14(POSICAO)
                            WHEN  'V'
                               MOVE  86  TO  CNPJ14(POSICAO)
                            WHEN  'W'
                               MOVE  87  TO  CNPJ14(POSICAO)
                            WHEN  'X'
                               MOVE  88  TO  CNPJ14(POSICAO)
                            WHEN  'Y'
                               MOVE  89  TO  CNPJ14(POSICAO)
                            WHEN  'Z'
                               MOVE  90  TO  CNPJ14(POSICAO)
                        END-EVALUATE
************************************************************************
*********  Subtração de 48 do sequencial da tabela ASCII
************************************************************************
                        SUBTRACT   48  FROM   CNPJ14(POSICAO)
                    ELSE
                        DISPLAY  "CNPJ invalido: "   X1
                        STOP  RUN                          
                    END-IF 
                END-IF
************************************************************************
*********  Atribui peso e soma
************************************************************************
                ADD  1              TO  CONTA-PESO
                COMPUTE  SOMA = SOMA + (CNPJ14(POSICAO) * PESO(IPESO))
           END-PERFORM
************************************************************************
********* Divide a soma por 11, se resto > 1, resto = 11 -resto
************************************************************************
           MOVE FUNCTION MOD(SOMA, 11) TO RESTO
           IF  RESTO                  LESS  2
               MOVE  ZERO          TO  DV1
           ELSE
               COMPUTE DV1 = 11 - RESTO 
           END-IF
           MOVE  DV1               TO  CNPJ14(13)
***********************************************************************
*********  APOS INCLUIR DV1 CALCULA DV2 
***********************************************************************
           MOVE 0                  TO  CONTA-PESO SOMA
           PERFORM                 VARYING  POSICAO
                                   FROM 13  BY  -1
                                   UNTIL  POSICAO = 0
                ADD  1             TO  CONTA-PESO
                COMPUTE  SOMA = SOMA + (CNPJ14(POSICAO) * PESO(IPESO))
           END-PERFORM
           MOVE FUNCTION MOD(SOMA, 11) TO RESTO
           IF RESTO                LESS  2
              MOVE  ZERO           TO  DV2 
           ELSE
              COMPUTE DV2 = 11 - RESTO 
           END-IF
           MOVE  DV2               TO  CNPJ14(14)
           STRING  BASE-1 "." BASE-2 "." BASE-3 "/" ORDEM "-" DV1 DV2 
                   INTO  CNPJ-D.
           DISPLAY  CNPJ-D.
           STOP RUN.
