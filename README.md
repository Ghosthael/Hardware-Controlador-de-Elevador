# Projeto Final: Controlador de Elevador Digital (16 Pavimentos)

## 📌 Informações da Disciplina
* **Instituição:** Aeronautics Institute of Technology (ITA)  
* **Divisão:** Division of Electronics Engineering (IEE)  
* **Departamento:** Department of Applied Electronics IEE-A  
* **Disciplina:** EEA-21 Digital Circuits  
* **Professor:** Prof. André F. Ponchet  

---

## 📖 1. Visão Geral do Projeto
Este projeto consiste no desenvolvimento e implementação de um controlador lógico digital para um elevador operando em um edifício de 16 pavimentos (térreo e 15 andares).  
O sistema abrange a lógica central de controle de movimento, a contagem de andares em tempo real e a interface de display de sete segmentos para o usuário.  

Para fins de modelagem e simplificação, a arquitetura assume uma única chamada de origem e uma única solicitação de destino por ciclo de operação do elevador.  
Um ciclo completo compreende o acionamento do elevador até o andar de origem e o subsequente transporte do passageiro até o andar de destino.  

---

## ⚙️ 2. Arquitetura do Controlador
O hardware do controlador é dividido em três blocos funcionais principais:
1. **Lógica de Controle (Máquina de Estados):** O núcleo do sistema, responsável por processar as entradas dos botões e os sinais dos sensores para determinar o próximo estado do elevador.
2. **Contador de Andares:** Um circuito sequencial (contador Up/Down) sincronizado pelo sensor de andares, que mantém o registro absoluto do andar atual (`FLR`).
3. **Módulo de Display:** Um decodificador que traduz o código binário do andar atual para um display visual de 7 segmentos.

---

## 🧠 3. Detalhamento da Máquina de Estados Finita (FSM)
A operação do elevador é regida por uma Máquina de Estados com cinco estados fundamentais. A transição entre eles depende da comparação contínua entre o Andar Atual (`FLR`), a Chamada de Origem (`FLRCALL`) e a Solicitação de Destino (`FLRREQ`).

### Estados e Lógica de Transição:
* **`WAIT` (Aguardar):**  
  * **Comportamento:** É o estado inicial do sistema. O elevador permanece ocioso no último andar atendido.  
  * **Transição:** O estado é rompido quando um sinal de chamada (`FLRCALL`) é registrado. A lógica compara o valor de `FLRCALL` com `FLR`:  
    * Se `FLRCALL > FLR`: Transita para o estado **UP**.  
    * Se `FLRCALL < FLR`: Transita para o estado **DOWN**.  
    * Se `FLRCALL = FLR`: Transita diretamente para o estado **STOP/OPEN**.  
* **`UP` (Subir):**  
  * **Comportamento:** O elevador aciona o motor para se mover ascendentemente em direção ao andar alvo.  
* **`DOWN` (Descer):**  
  * **Comportamento:** O elevador aciona o motor para se mover descendentemente em direção ao andar alvo.  
* **`STOP/OPEN` (Parar/Abrir):**  
  * **Comportamento:** Acionado assim que o andar atual (`FLR`) se iguala ao andar alvo (`FLRCALL` ou `FLRREQ`). Um sinal de parada é emitido para o motor e o comando de abertura de portas é disparado.  
  * **Transição:** Após o embarque/desembarque, o sistema transita para o estado de fechamento.  
* **`CLOSE` (Fechar):**  
  * **Comportamento:** Mantém a porta aberta durante um tempo predefinido (Timer `T`) para permitir a entrada ou saída segura dos passageiros, fechando-a em seguida.  
  * **Transição:** Retorna ao estado `WAIT` se o ciclo terminou, ou avalia `FLRREQ` para iniciar a segunda metade do ciclo (transporte do passageiro).  

---

## 🚥 4. Dicionário de Sinais de Controle
Para a interfaceamento entre os módulos, os seguintes sinais digitais foram definidos:

### Entradas de Dados e Sensores
* **`FLR`**: Código binário (4 bits para 16 andares) representando o andar atual.  
* **`Floor sensor pulse`**: Pulso de *clock* gerado a cada andar cruzado, alimentando o contador.  
* **`FLRCALL`**: Código binário do andar onde o botão externo foi pressionado.  
* **`Call pulse`**: Pulso de *Enable* para armazenar o `FLRCALL` no registrador.  
* **`FLRREQ`**: Código binário do andar de destino selecionado pelo passageiro internamente.  
* **`Request pulse`**: Pulso de *Enable* para armazenar o `FLRREQ` no registrador.  

### Saídas de Atuação
* **`UP`**: Sinal de comando (Nível Lógico 1) para o motor subir.  
* **`DOWN`**: Sinal de comando (Nível Lógico 1) para o motor descer.  
* **`STOP`**: Sinal de interrupção do motor.  
* **`OPEN`**: Comando para o atuador de abertura das portas.  
* **`CLOSE`**: Comando para o atuador de fechamento das portas.  

---

## 🛠️ 5. Etapas de Desenvolvimento e Execução
O projeto exige a execução sequencial de 5 etapas rigorosas para validação da lógica digital:

1. **Modelagem de Estados:** Expandir o diagrama de estados para suportar a codificação de 16 pavimentos (exigindo variáveis de estado e registradores de 4 bits, indo de `0000` a `1111`).  
2. **Adequação do Diagrama Lógico:** Modificar a arquitetura base (Figura 3 do roteiro) para acomodar os barramentos de 4 bits necessários para os 16 andares, ajustando flip-flops, comparadores de magnitude e multiplexadores.  
3. **Codificação HDL (Verilog):** Traduzir a máquina de estados e os blocos combinacionais/sequenciais para a linguagem Verilog. O código VHDL do livro *Digital Fundamentals* (Thomas L. Floyd, págs. 608-614) serve como paradigma estrutural para a tradução.  
4. **Desenvolvimento do Testbench:** Criar um ambiente de simulação rigoroso (`testbench`) para injetar estímulos (*clock*, chamadas, requisições) e validar as formas de onda de saída do controlador.  
5. **Análise e Relatório:** Comentar o comportamento transiente e de regime estacionário do elevador com base nos resultados obtidos no *testbench*, justificando cada transição de estado.  

---
## 6. Integrantes do Grupo
- Ricardo Cardoso
- João Gabriel
- Luiz Satoshi
- Jansen Do Nascimento
---

## 7. Estrutura do Projeto:
projeto_elevador/
├── .gitignore
├── README.md
├── Makefile
├── docs/
│   ├── roteiro_exame_elevador.pdf
│   ├── diagrama_estados.drawio
│   └── relatorio_equipe.pdf
├── rtl/
│   ├── elevator_pkg.sv
│   ├── elevator_fsm.sv
│   ├── floor_counter.sv
│   ├── display_decoder.sv
│   └── elevator_top.sv
├── tb/
│   ├── tb_elevator_top.sv
│   └── tb_elevator_fsm.sv
├── sim/
│   └── wave.do
└── scripts/
    └── compile.tcl
