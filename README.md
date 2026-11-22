# ValidadorCargoBot

Validador da linguagem de comandos do robô **CargoBot** (A3 – Etapa 4), escrito em C# (.NET).

Os padrões de inteiros positivos e identificadores seguem os AFDs modelados no JFLAP (Etapa 3).

## O que é validado

- Delimitadores `INICIO` e `FIM` (primeira e última linha não vazia)
- Comandos e número de argumentos: `MOVER`, `COLETAR`, `DEPOSITAR`, `AGUARDAR`, `REPETIR`, `FIMREP`
- Inteiros positivos: `^[1-9][0-9]*$` (sem zero e sem zero à esquerda)
- Identificadores: `^[A-Z][A-Z0-9_]*$` (começam com letra maiúscula)
- Direções: `NORTE`, `SUL`, `LESTE`, `OESTE`
- Blocos `REPETIR`/`FIMREP` aninhados, controlados por pilha
- Cada bloco de repetição precisa ter pelo menos uma ação
- O programa precisa ter pelo menos uma ação

## Como executar

```bash
dotnet run                          # valida teste.txt
dotnet run -- testes/erro_zero.txt  # valida outro arquivo
```

Saída esperada para `teste.txt`:

```
Arquivo valido: todos os comandos respeitam as regras.
```

## Arquivos de teste

`teste.txt` é válido. Os arquivos em `testes/` cobrem um erro cada (sem `INICIO`, sem `FIM`, zero, zero à esquerda, identificador inválido, direção inválida, bloco vazio, `FIMREP` sem abertura, `REPETIR` não fechado, argumentos faltando, comando desconhecido, programa sem ação).

## Autômatos (JFLAP)

Em `jflap/`: `inteiros.jff` e `identificadores.jff`.
