# ChargeGrid Intelligence — Módulo Assembly

Projeto desenvolvido para o EV Challenge 2026 (FIAP + GoodWe) como parte da Sprint 1 da disciplina de Arquitetura e Organização de Computadores.

---

## Quem somos

Turma 1CCPY — FIAP

| Nome | RM |
|---|---|
| Jair Fereira Dos Santos Neto | 569682 |
| Matheus da Costa Goncalves | 570756 |
| Yan Luiz Neves Lemos | 571717 |
| Arthur dos Santos Bezerra | 569721 |
| Carlos Henrique Fratezi | 571792 |

---

## O que é o ChargeGrid

O ChargeGrid Intelligence é uma plataforma que a gente tá desenvolvendo pra gerenciar eletropostos comerciais. A ideia é conectar geração solar, bateria estacionária e carregadores de carro elétrico num sistema só — que distribui a energia de forma inteligente, cobra o usuário, e evita multas de ultrapassagem de demanda.

O sistema tem três camadas:

```
Nuvem       →   IA, tarifação, dashboard, pagamento
Conectividade →  MQTT, 4G/WiFi, OCPP
Edge (física) →  Carregador, sensores, microcontrolador  ← aqui é o foco desta sprint
```

---

## O que a gente fez nessa sprint

Nessa sprint o desafio era trazer conceitos de arquitetura de computadores pro projeto. A gente focou na camada Edge — a parte do sistema que fica dentro do próprio eletroposto e precisa tomar decisões rápidas, sem depender da nuvem.

O problema que a gente identificou é que a maioria dos eletropostos usa software de alto nível (Python, Node.js) pra operações que poderiam ser feitas com muito menos instrução de CPU. Cada instrução a mais é ciclo de clock a mais, que é consumo de energia a mais.

A proposta foi escrever os módulos mais críticos direto em Assembly — menos abstração, menos overhead, mais eficiência.

---

## O que tem no código

Três módulos em Assembly x86 (NASM), cada um simulando uma operação crítica do eletroposto:

### `sensor_read.asm` — Leitura de sensor
Verifica se a tensão lida está dentro da faixa segura de operação. A lógica é: tensão lida menos limite mínimo. Se o resultado for positivo, tá ok. Resultado esperado: `03`.

```nasm
mov al, 22      ; tensão lida (220V / 10)
sub al, 19      ; subtrai limite mínimo (190V / 10)
                ; resultado = 3 → dentro do limite
```

### `charge_control.asm` — Controle de carga
Simula o peak shaving: se o consumo total da instalação ultrapassar o limite contratado, o sistema reduz a potência do carregador automaticamente. Resultado esperado: `12` (kW após redução).

```nasm
mov al, 90      ; consumo total (kW)
sub al, 80      ; subtrai limite contratado → excesso = 10
mov bl, 22      ; potência atual do carregador
sub bl, al      ; nova potência = 22 - 10 = 12 kW
```

### `auth.asm` — Autenticação
Compara o token lido pelo sensor RFID com o token autorizado armazenado localmente. Se a subtração der zero, acesso liberado. Se der diferente de zero, acesso negado. No exemplo atual dá `02` (negado). Pra simular acesso liberado, basta igualar os dois tokens.

```nasm
mov al, 7       ; token lido pelo RFID
sub al, 5       ; token autorizado armazenado
                ; resultado = 2 → tokens diferentes → acesso negado
                ; resultado = 0 → tokens iguais    → acesso liberado
```

---

## Por que Assembly faz diferença aqui

A camada Edge do eletroposto precisa tomar decisões em milissegundos — detectar sobretensão, cortar carga, autenticar usuário. Quando você escreve isso em Python ou JavaScript, o processador executa várias instruções extras só de overhead de linguagem (abertura de stack frame, chamada de função, gerenciamento de memória).

Em Assembly, você controla exatamente o que o processador executa. Menos instruções por operação = menos ciclos de clock = menos energia consumida.

Num único eletroposto parece pouco. Mas numa rede com centenas de postos rodando 24h por dia, isso escala bastante.

---

## Tecnologias usadas

- **Assembly x86 (NASM)** — implementação dos módulos
- **OnlineGDB** — ambiente de simulação e teste
- **Conceitos aplicados**: registradores, operações aritméticas, syscalls Linux, ciclos de clock, hierarquia de memória


---

## Relação com sustentabilidade

O ChargeGrid no geral já tem um impacto sustentável direto — integra solar, bateria e carregador EV pra maximizar o uso de energia limpa e zerar o carbono das recargas.

O módulo Assembly entra como uma camada extra disso: tornar o sistema de controle em si mais eficiente. Faz sentido que uma plataforma pensada pra economizar energia também gaste o mínimo possível pra funcionar.

---

*EV Challenge 2026 · FIAP + GoodWe · Turma 1CCPY*
