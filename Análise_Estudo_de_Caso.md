# Estudo de caso Mineração de Dados
## INF0414 | Rogério Salvini 'RS' 

Foi disponibilizado um dataset sobre **Condição cardíaca de crianças e adolescentes** para trabalharmos. O dataset conta com as seguintes variáveis:

| Variável | Descrição |
|---|---|
| ID | ID do paciente anônimo |
| Peso | peso do paciente |
| Altura | altura do paciente |
| IMC | índice de massa corporal |
| Atendimento | data da visita |
| DN | data de nascimento |
| IDADE | idade |
| Convenio | seguro de saúde |
| PULSOS | pulsação |
| PA SISTOLICA | pressão arterial sistólica (PAS) |
| PA DIASTOLICA | pressão arterial diastólica (PAD) |
| PPA | resultado PAS/PAD |
| NORMAL X ANORMAL | ausência ou presença de patologia |
| B2 | tipo do segundo som cardíaco |
| SOPRO | tipo de sopro |
| FC | frequência cardíaca |
| HDA 1 | histórico da doença 1 |
| HDA 2 | histórico da doença 2 (outro histórico) |
| SEXO | sexo do paciente |
| MOTIVO1 | primeiro motivo para ser encaminhado para a clínica de cardiologia |
| MOTIVO2 | segundo motivo para ser encaminhado para a clínica de cardiologia |

---

O objetivo principal do estudo de caso é aplicar os métodos de **KDD para extrairmos conhecimento útil dos dados**, descobrindo as variáveis-chave que juntar corroboram para o surgimentos das adversas condições cardíacas em crianças e adolescentes. 
Dado o contexto, as próximas etapas deste arquivo tratam-se as análises feitas à partir dos dados.

Arthur 'K' Marques

---

# Etapa 0: Análise do Dataset 

O Dataset conta com **12873 linhas**, com um total de **21 colunas** conforme descrito no bloco anterior.

| Coluna | Tipo de Dado | Registros (Não-Nulos) | Dados Faltantes |
| :--- | :--- | :--- | :--- |
| ID | int64 | 12873 | 0 |
| Peso | float64 | 12555 | 318 |
| Altura | int64 | 12873 | 0 |
| IMC | float64 | 8146 | 4727 |
| Atendimento | object | 11890 | 983 |
| DN | object | 11497 | 1376 |
| IDADE | float64 | 11377 | 1496 |
| Convenio | object | 8765 | 4108 |
| PULSOS | object | 11679 | 1194 |
| PA SISTOLICA | float64 | 5143 | 7730 |
| PA DIASTOLICA | float64 | 5133 | 7740 |
| PPA | object | 12656 | 217 |
| NORMAL X ANORMAL | object | 11705 | 1168 |
| B2 | object | 11695 | 1178 |
| SOPRO | object | 11706 | 1167 |
| FC | object | 11005 | 1868 |
| HDA 1 | object | 8603 | 4270 |
| HDA2 | object | 407 | 12466 |
| SEXO | object | 12869 | 4 |
| MOTIVO1 | object | 11818 | 1055 |
| MOTIVO2 | object | 9377 | 3496 |

## Pontos de atenção:
- Há um grande número de informações faltantes, e algumas podem ser completadas utilizando colunas paralelas.
- Peso, altura e IMC podem ser calculados utilizando uma das 2 outras variáveis.
- Idades podem ser calculadas usando a data de nascimento e data do atendimento.
- Estudarei descartar algumas colunas, como IMC no lugar de peso e altura, PPA no lugar de PA diastólica e sistólica, etc.
- O valor numérico de algumas variáveis pode ser discretizado, como faixa etária e obesidade.

---

# Etapa 1: Limpeza dos dados 

## A) Peso <-> Altura <-> IMC
Para nossa análise, os dados tornam-se redundantes tendo em vista que a variável IMC jác possui todas as informações dentro de si.

No dataset, temos a seguinte porcentagem de ausência:
- Peso       2.47%
- Altura     0%
- IMC       36.72%

É importante ressaltar que, apesar de preenchidos, muitos tem valor = 0.
- Total de pacientes sem IMC: 4727

    Desses,  4460 tem Altura = 0

    Desses, 2500 tem Peso = 0 