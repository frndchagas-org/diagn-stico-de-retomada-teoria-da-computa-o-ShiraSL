[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/zHqjFsRx)
# Diagnóstico de retomada - Teoria da Computação

Esta atividade serve para mapear o que você já domina sobre linguagens formais, autômatos, gramáticas e computabilidade.

Responda individualmente. Use suas palavras. Se usar IA depois da primeira tentativa, registre o uso na seção 7.

## 1. Mapa do que eu lembro

Marque cada tópico como: lembro bem, lembro parcialmente, não lembro, nunca vi ou não tenho certeza.

- alfabeto: lembro bem
- cadeia: lembro parcialmente
- linguagem:lembro bem
- gramática: lembro bem
- autômato finito: lembro parcialmente
- linguagem regular: não lembro
- linguagem livre de contexto: não lembro
- linguagem sensível ao contexto: não lembro
- linguagem irrestrita:não lembro
- hierarquia de Chomsky: lembro parcialmente
- computabilidade: lembro parcialmente
- máquina de Turing: lembro bem

## 2. Definições com exemplo

Explique, com suas palavras e com um exemplo simples, usando o alfabeto Sigma = {a, b}.

1. O que é um alfabeto?
 conjunto de símbolos, ex: {a, b}
2. O que é uma cadeia?
sequência de símbolos do Σ, ex: "aab"
3. O que é uma linguagem?
conjunto de cadeias, ex: { aⁿb | n ≥ 0 }
4. O que é uma gramática?
regras que geram uma linguagem, ex: S → aS | b

## 3. Linguagens

Considere as linguagens:

text
L1 = { w em {0,1}* | w termina com 01 }
L2 = { a^n b^n | n >= 0 }
L3 = { a^n b^n c^n | n >= 0 }


Para cada linguagem:

1. escreva três palavras que pertencem à linguagem;
no L1 = 001101 ,  011001, 001
   L2= ab, aabb, aaaabbbb
   L3= aabbcc, aaaabbbbcccc, abc
2. escreva duas palavras que não pertencem;
no L1= 0011, 011100
   L2= aab, aaabb
   L3 = aabbc, aabc
3. diga, se souber, em qual classe ela provavelmente se encaixa;
 L1= Tipo 3 (Regular)
 L2= Não sei
 L3 = Não sei
4. explique o motivo em linguagem simples.
   Não sei

Não há problema em dizer "não sei". Nesse caso, escreva o que te deixou em dúvida.

## 4. Autômato finito

Considere o autômato abaixo, sobre o alfabeto `{0,1}`:

```text
Estados: q0, q1, q2
Estado inicial: q0
Estado final: q2

Transições:
q0 --0--> q1
q0 --1--> q0
q1 --0--> q1
q1 --1--> q2
q2 --0--> q1
q2 --1--> q0
```

Responda:

1. Qual linguagem esse autômato parece reconhecer?
 Contém a substring "01"
2. Execute manualmente as cadeias abaixo e diga se aceita ou rejeita:
   - `01` Aceita
| Passo | Estado atual | Símbolo lido | Próximo estado |
|-------|-------------|--------------|----------------|
| 1 | q0 | 0 | q1 |
| 2 | q1 | 1 | q2 |

   - `101` Aceita
| Passo | Estado atual | Símbolo lido | Próximo estado |
|-------|-------------|--------------|----------------|
| 1 | q0 | 1 | q0 |
| 2 | q0 | 0 | q1 |
| 3 | q1 | 1 | q2 |

   - `100`  Rejeita
| Passo | Estado atual | Símbolo lido | Próximo estado |
|-------|-------------|--------------|----------------|
| 1 | q0 | 1 | q0 |
| 2 | q0 | 0 | q1 |
| 3 | q1 | 0 | q1 |

   - `1101`   Aceita
| Passo | Estado atual | Símbolo lido | Próximo estado |
|-------|-------------|--------------|----------------|
| 1 | q0 | 1 | q0 |
| 2 | q0 | 1 | q0 |
| 3 | q0 | 0 | q1 |
| 4 | q1 | 1 | q2 |

   - `111` Rejeita
| Passo | Estado atual | Símbolo lido | Próximo estado |
|-------|-------------|--------------|----------------|
| 1 | q0 | 1 | q0 |
| 2 | q0 | 1 | q0 |
| 3 | q0 | 1 | q0 |


3. Monte uma tabela curta mostrando o caminho dos estados para pelo menos duas cadeias.
| Cadeia | Caminho de estados | Resultado |
|--------|--------------------|-----------|
| 01 | q0 → q1 → *q2* | ✅ Aceita |
| 101 | q0 → q0 → q1 → *q2* | ✅ Aceita |
| 100 | q0 → q0 → q1 → q1 | ❌ Rejeita |
| 1101 | q0 → q0 → q0 → q1 → *q2* | ✅ Aceita |
| 111 | q0 → q0 → q0 → q0 | ❌ Rejeita |


## 5. Gramática

Considere a gramática:

```text
S -> aS
S -> b
```

Responda:

1. Gere cinco cadeias produzidas por essa gramática.
| Derivação | Cadeia gerada |
|-----------|---------------|
| S → b | b |
| S → aS → ab | ab |
| S → aS → aaS → aab | aab |
| S → aS → aaS → aaaS → aaab | aaab |
| S → aS → ... → aaaaab | aaaaab |

2. Descreva a linguagem em palavras.
L = { aⁿb | n ≥ 0 }

3. Essa gramática parece regular, livre de contexto ou outra classe? Justifique de forma simples.
- S → aS → um terminal (a) seguido de um não-terminal (S) à direita ✅
- S → b → apenas um terminal

## 6. Ponto de dificuldade

Escolha um tópico da lista inicial e escreva:

1. o que você entende dele;
Entendo que alfabeto é só um conjunto finito de símbolos — tipo {a, b} ou {0, 1} — e que cadeia é qualquer sequência montada com esses símbolos. 
2. onde você se confunde;
A minha trava é na cadeia vazia ε. Eu sei que ela existe e que "tem comprimento zero", mas na hora de usar em exercícios bate uma insegurança: ela pertence à linguagem ou não? 
3. que tipo de explicação ajudaria: desenho, exemplo, exercício guiado, analogia, prova passo a passo ou lista curta.
Eu não consigo pensar em nenhuma maneira exata, mas desenho ajuda bastante.
## 7. Uso de IA, se houver

Se você usou IA depois da primeira tentativa, registre:

```text
Pergunta feita: Com base nessa questão me ajude a montar a cadeia
Resumo da resposta: Ele me entregou com cadeia, caminhos e resultados
Como eu verifiquei: A ordem do cadeia com enunciado e com base no meu grafico anterior
O que eu alterei na minha resposta: Alterou a maneira que estava que fazendo grafico
O que ainda não entendi: A questão em si entendi
```

## Submissão no Moodle

Depois de finalizar, copie no Moodle:

```text
Repositório:
Commit final:
Autoavaliação: nível atual, maior dificuldade e tópico que precisa ser retomado.
```
