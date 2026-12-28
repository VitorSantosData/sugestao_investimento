# Simulador de Investimentos em FIIs
Planilha em Excel para planejar aportes mensais em fundos imobiliários.

## Perguntas respondidas
| Pergunta | Célula |
|---|---|
| Quanto investir por mês? | D16 (sugestão de 30% do salário em D13) |
| Por quantos anos? | D17 |
| Qual a taxa de rendimento mensal? | D18 |
| Qual o patrimônio acumulado? | D19 |
| Quais os dividendos mensais? | D20 |

Há também cenários de 2, 5, 10, 20 e 30 anos (linhas 23 a 27).

## Fórmulas
- **VF**: calcula o patrimônio a partir da taxa, do prazo e do aporte.
- **PROCV**: busca na aba `tabela_apoio` o percentual de cada tipo de FII conforme o perfil.

## Intervalos nomeados
`aporte`, `qtd_anos`, `Taxa_mensal`, `patrimonio`, `rendimento_carteira`

## Percentuais por perfil
| Tipo | Conservador | Moderado | Agressivo |
|---|---|---|---|
| Papel | 30% | 32% | 50% |
| Tijolo | 50% | 35% | 10% |
| Híbridos | 10% | 8% | 5% |
| FOFs | 10% | 5% | 5% |
| Desenvolvimento | 0% | 10% | 20% |
| Hotelarias | 0% | 10% | 10% |

Origem: DIO

## O que mudei em relação à ferramenta do Expert
Adicionei um novo banner e alterei as cores

*Projeto de estudo. Não é recomendação de investimento.*
## Demonstração

### Perfil Conservador
<img width="1920" height="1080" alt="conservador png" src="https://github.com/user-attachments/assets/f3b453b3-2d1b-4bd4-a5cb-ce5c5385e13c" />

### Perfil Agressivo
<img width="1920" height="1080" alt="agressivo png" src="https://github.com/user-attachments/assets/ef601d3c-9584-49a6-9d93-aac4b8eacc8d" />
