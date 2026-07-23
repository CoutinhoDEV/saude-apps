# Apps de Saúde — Diário Alimentar

Dois aplicativos web de acompanhamento nutricional, construídos como páginas HTML autocontidas (sem framework, sem backend obrigatório, sem instalação). Rodam direto no navegador do celular ou do computador e podem ser adicionados à tela inicial como aplicativos.

**Acesso:** https://coutinhodev.github.io/saude-apps/

| App | Descrição | Link |
|---|---|---|
| 🍴 **Comanda** | Diário alimentar com cardápio pré-definido e sincronização opcional com Notion | [/comanda/](https://coutinhodev.github.io/saude-apps/comanda/) |
| 🥗 **Meu Diário** | Versão totalmente personalizável, com cálculo automático de metas | [/esposa/](https://coutinhodev.github.io/saude-apps/esposa/) |

---

## Índice

- [Visão geral](#visão-geral)
- [Funcionalidades](#funcionalidades)
- [Metodologia dos cálculos](#metodologia-dos-cálculos)
- [Base de dados de alimentos](#base-de-dados-de-alimentos)
- [Arquitetura técnica](#arquitetura-técnica)
- [Exportação de dados](#exportação-de-dados)
- [Instalação no celular](#instalação-no-celular)
- [Limitações conhecidas](#limitações-conhecidas)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Aviso](#aviso)

---

## Visão geral

Ambos os aplicativos resolvem o mesmo problema — registrar o que se come ao longo do dia e acompanhar calorias, proteína e carboidrato contra uma meta — com abordagens diferentes:

**Comanda** parte de um cardápio fixo, montado previamente com opções pré-calculadas por refeição. O registro é feito com um toque, sem digitação. Voltado para quem segue um plano alimentar definido e quer velocidade no lançamento.

**Meu Diário** não pressupõe nenhum cardápio. O usuário informa seus dados corporais no primeiro acesso, o aplicativo calcula as metas, e a alimentação é registrada por busca em uma base de alimentos. Voltado para quem não conhece os valores nutricionais dos alimentos e precisa que o sistema faça esse trabalho.

---

## Funcionalidades

### Comuns aos dois aplicativos

- **Registro por refeição** — itens organizados em Pré-treino, Café da manhã, Almoço, Lanche, Jantar e Ceia
- **Painel de acompanhamento** — calorias, proteína e carboidrato consumidos no dia, comparados às metas, com barras de progresso e indicador de estado (abaixo / dentro / acima da meta)
- **Registro de suplementos** — com controle de dose e unidade (gramas, cápsulas, dosador)
- **Histórico** — consolidado dos dias anteriores
- **Relatório em PDF** — do dia, formatado para impressão ou envio a profissional de saúde
- **Backup e restauração** — exportação e importação dos dados em JSON
- **Tema claro e escuro** — acompanha a preferência do sistema operacional
- **Ícone próprio** — gerado em runtime, aplicado ao adicionar o app à tela inicial

### Exclusivas da Comanda

- **Cardápio pré-definido** — 3 a 5 opções por refeição, com gramaturas e macronutrientes já calculados
- **Sinalização de opções econômicas** — itens marcados como "barato", "sempre tem em casa", "despensa", para os dias em que falta variedade, dinheiro ou ingrediente
- **Metas diferenciadas** — faixas distintas para dia de treino e dia de descanso
- **Sincronização com Notion** — persistência em banco de dados externo (disponível apenas quando executado dentro do ambiente claude.ai)
- **Relatório analítico** — médias de 14 dias com interpretação automatizada dos resultados

### Exclusivas do Meu Diário

- **Configuração inicial guiada** — coleta de sexo, idade, peso, altura, nível de atividade e objetivo
- **Cálculo automático de metas** — derivadas dos dados corporais informados
- **Busca em base de alimentos** — com seleção de porção em medidas caseiras
- **Cadastro de alimentos personalizados** — a partir dos valores do rótulo do produto
- **Personalização visual** — seis opções de cor de destaque
- **Edição de metas** — recálculo automático ou entrada manual

---

## Metodologia dos cálculos

### 1. Taxa Metabólica Basal (TMB)

Utiliza a equação de **Mifflin-St Jeor** (1990), considerada a de melhor acurácia para população geral não-atlética pela *Academy of Nutrition and Dietetics*.

```
Homem:   TMB = (10 × peso) + (6,25 × altura) − (5 × idade) + 5
Mulher:  TMB = (10 × peso) + (6,25 × altura) − (5 × idade) − 161
```
> peso em quilogramas · altura em centímetros · idade em anos · resultado em kcal/dia

A TMB representa o gasto energético em repouso absoluto — a energia consumida apenas para manter as funções vitais.

### 2. Gasto Energético Total (GET)

A TMB é multiplicada por um fator que representa o nível de atividade física habitual:

```
GET = TMB × fator de atividade
```

| Nível | Descrição | Fator |
|---|---|---|
| Sedentário | Pouco ou nenhum exercício | 1,200 |
| Leve | Exercício 1–3 dias por semana | 1,375 |
| Moderado | Exercício 3–5 dias por semana | 1,550 |
| Intenso | Exercício 6–7 dias por semana | 1,725 |

### 3. Meta calórica

O GET é ajustado conforme o objetivo declarado:

```
Meta = GET × multiplicador do objetivo
```

| Objetivo | Multiplicador | Efeito |
|---|---|---|
| Perder gordura | 0,82 | Déficit de 18% |
| Manter o peso | 1,00 | Equilíbrio |
| Ganhar músculo | 1,10 | Superávit de 10% |

O resultado é arredondado para o múltiplo de 10 mais próximo.

> **Fundamentação do déficit:** 18% foi adotado por situar-se na faixa de déficit moderado (15–20%), associada na literatura à perda de gordura com preservação de massa magra. Déficits agressivos (acima de 25%) tendem a aumentar a perda de massa muscular e a reduzir a adesão ao plano.

### 4. Meta de proteína

Calculada em gramas por quilograma de peso corporal:

| Objetivo | g/kg | Justificativa |
|---|---|---|
| Manter o peso | 1,6 | Manutenção de massa magra |
| Perder gordura | 1,8 | Maior ingestão preserva músculo em déficit calórico |
| Ganhar músculo | 1,8 | Suporte à síntese proteica |

```
Meta de proteína = peso × (1,6 ou 1,8)
```

O resultado é arredondado para o múltiplo de 5 mais próximo.

### 5. Cálculo de macronutrientes por porção

Todos os alimentos da base são armazenados com valores referentes a **100 gramas**. O cálculo para qualquer quantidade é uma proporção direta:

```
valor da porção = (valor por 100 g × gramas consumidos) ÷ 100
```

**Exemplo:** frango grelhado tem 159 kcal e 32 g de proteína por 100 g. Um filé de 120 g resulta em:

```
Calorias:  (159 × 120) ÷ 100 = 190,8 → 191 kcal
Proteína:  (32 × 120) ÷ 100  = 38,4  → 38 g
```

Os valores exibidos e armazenados são arredondados para números inteiros.

### 6. Conversão de alimentos cadastrados pelo usuário

Quando o rótulo informa valores por porção (e não por 100 g), o aplicativo normaliza antes de armazenar:

```
valor por 100 g = (valor da porção × 100) ÷ gramas da porção
```

**Exemplo:** uma barra de proteína com 120 kcal em 30 g é armazenada como 400 kcal por 100 g.

### 7. Estados do indicador de meta

**Comanda** (trabalha com faixas mínimo–máximo):

| Estado | Condição |
|---|---|
| Acima da meta | valor > máximo |
| Dentro da meta | valor ≥ mínimo |
| Construindo o dia | valor < mínimo |

**Meu Diário** (trabalha com valor único, com tolerância):

| Estado | Condição |
|---|---|
| Acima da meta | valor > meta × 1,05 |
| Dentro da meta | valor ≥ meta × 0,90 |
| Construindo o dia | demais casos |

A tolerância de ±5–10% evita que uma diferença nutricionalmente irrelevante seja sinalizada como erro.

### 8. Relatório analítico (Comanda)

Agrega os últimos 14 dias registrados e calcula as médias diárias de calorias, proteína e carboidrato. Sobre essas médias, aplica regras de interpretação:

| Métrica | Faixa | Interpretação |
|---|---|---|
| Proteína | ≥ 120 g | Meta atingida |
| Proteína | 100–119 g | Próxima da meta |
| Proteína | < 100 g | Abaixo da meta — prioridade de correção |
| Calorias | > 2.500 | Acima da faixa alvo |
| Calorias | < 1.500 | Déficit excessivo |
| Creatina | dias registrados vs. total | Verificação de consistência de uso |

O relatório também sinaliza quando a amostra é pequena (menos de 3 dias), caso em que as médias não são estatisticamente úteis.

---

## Base de dados de alimentos

A base embarcada contém **46 alimentos** de consumo habitual no Brasil, com valores extraídos da **TACO — Tabela Brasileira de Composição de Alimentos** (NEPA/Unicamp, 4ª edição), referência pública nacional.

Cada registro armazena:

| Campo | Conteúdo |
|---|---|
| `nome` | Denominação do alimento |
| `kcal` | Valor energético por 100 g |
| `prot` | Proteína por 100 g |
| `carb` | Carboidrato por 100 g |
| `porcoes` | Medidas caseiras e seus equivalentes em gramas |

**Categorias cobertas:** cereais e massas, leguminosas, carnes e pescados, ovos, laticínios, panificados, tubérculos, frutas, hortaliças, oleaginosas e complementos.

As **medidas caseiras** traduzem gramatura em referências práticas — "1 concha (80 g)", "4 colheres (100 g)", "1 filé (120 g)", "1 pote (170 g)" — dispensando o uso de balança para o registro cotidiano.

Alimentos ausentes da base podem ser cadastrados pelo usuário a partir do rótulo do produto e permanecem disponíveis para reutilização.

---

## Arquitetura técnica

### Princípios

- **Arquivo único** — cada aplicativo é um HTML autocontido, com CSS e JavaScript embutidos
- **Sem dependências externas** — nenhuma biblioteca, framework ou CDN
- **Sem build** — o arquivo servido é o arquivo escrito
- **Offline-first** — após o primeiro carregamento, funciona sem conexão
- **JavaScript ES5** — compatibilidade ampla com navegadores móveis

### Persistência

Os dados são gravados no `localStorage` do navegador, isolados por dispositivo e por origem.

| Chave | Aplicativo | Conteúdo |
|---|---|---|
| `comanda_diario_v1` | Comanda | Registros diários e estado de treino |
| `comanda_alimentos_custom` | Comanda | Alimentos cadastrados pelo usuário |
| `diario_pessoal_v1` | Meu Diário | Perfil, metas, registros e alimentos personalizados |

**Modelo de dados (Meu Diário):**

```javascript
{
  perfil: {
    nome, sexo, idade, peso, altura,
    atividade, objetivo,
    metaKcal, metaProt, accent
  },
  dias: {
    "2026-07-23": {
      itens: [
        { id, ref, nome, qtd, kcal, prot, carb }
      ]
    }
  },
  alimentosCustom: [
    { nome, kcal, prot, carb, porcoes }
  ]
}
```

### Geração do ícone

O ícone do aplicativo é desenhado em `<canvas>` durante a inicialização, convertido em PNG (data URI) e injetado no documento como `apple-touch-icon` e `icon`. Isso permite ícone próprio sem depender de arquivo de imagem hospedado. No Meu Diário, o ícone é regenerado quando o usuário altera a cor de destaque.

### Integração com Notion (Comanda)

Quando executada dentro do ambiente claude.ai, a Comanda detecta a interface `window.claude.mcp` e sincroniza os registros com um banco de dados Notion — gravação a cada item lançado, leitura na abertura do dia, e movimentação para uma página de descarte na exclusão.

Fora desse ambiente, a ausência da interface é detectada na inicialização e o aplicativo opera exclusivamente com armazenamento local, sem erro ou perda de funcionalidade. O estado da sincronização é exibido ao usuário no cabeçalho.

---

## Exportação de dados

| Formato | Conteúdo | Mecanismo |
|---|---|---|
| **PDF** | Relatório do dia: identificação, metas, totais consumidos e detalhamento por refeição | Folha de estilo `@media print` + `window.print()` |
| **JSON** | Backup completo de todos os dados | Download via Blob |

O relatório em PDF é gerado por impressão nativa do navegador — em qualquer sistema, a caixa de impressão oferece a opção "Salvar como PDF". Esse método dispensa bibliotecas de geração de PDF e funciona igualmente em desktop e dispositivos móveis.

> **Sobre o formato GPX:** não se aplica a estes aplicativos. GPX (*GPS Exchange Format*) armazena coordenadas geográficas de percursos e é utilizado por aplicativos de corrida e ciclismo. Um diário alimentar não produz dados de trajeto. Dados de treino em GPX devem ser exportados pelo aplicativo que registra a atividade física.

---

## Instalação no celular

Os aplicativos funcionam no navegador, mas podem ser instalados na tela inicial para abrir em tela cheia, como um aplicativo nativo.

**iOS (Safari)**
1. Abrir o endereço no Safari
2. Tocar no botão Compartilhar
3. Selecionar "Adicionar à Tela de Início"
4. Confirmar

**Android (Chrome)**
1. Abrir o endereço no Chrome
2. Abrir o menu (⋮)
3. Selecionar "Adicionar à tela inicial" ou "Instalar aplicativo"

---

## Limitações conhecidas

**Armazenamento local não é permanente.** Os dados residem no navegador do dispositivo. Sistemas operacionais móveis — o iOS em particular — podem remover dados de aplicativos web após períodos prolongados sem uso (aproximadamente sete dias). Recomenda-se exportar backup periodicamente.

**Não há sincronização entre dispositivos.** Cada aparelho mantém seus próprios dados. A transferência é feita manualmente por exportação e importação de backup. A exceção é a Comanda executada dentro do claude.ai, que sincroniza via Notion.

**Valores nutricionais são estimativas.** Os dados da TACO representam médias de composição. Variações de espécie, corte, origem, método de preparo e marca produzem diferenças reais. As entradas do cardápio da Comanda são estimativas de preparações compostas.

**As equações têm margem de erro.** Mifflin-St Jeor apresenta desvio típico de ±10% em relação à calorimetria indireta. Os fatores de atividade são aproximações categóricas. As metas calculadas são ponto de partida, não prescrição — devem ser ajustadas conforme o resultado observado ao longo das semanas.

---

## Estrutura do repositório

```
saude-apps/
├── index.html          # Portal de acesso aos dois aplicativos
├── comanda/
│   └── index.html      # Comanda — Diário Alimentar
├── esposa/
│   └── index.html      # Meu Diário Alimentar
└── README.md
```

Publicado via GitHub Pages a partir da raiz do branch `main`.

---

## Aviso

Estes aplicativos são ferramentas de registro e cálculo para uso pessoal. Não constituem orientação nutricional, diagnóstico ou tratamento, e não substituem acompanhamento de nutricionista ou médico. As metas geradas são estimativas baseadas em equações populacionais e desconsideram condições clínicas, uso de medicamentos, restrições alimentares, gestação, lactação e demais particularidades individuais.

Recomenda-se avaliação profissional antes de adotar qualquer alteração significativa de dieta ou rotina de exercícios.
