<div align="center">

# ☀️ Simulador de Gnômon, Linha Meridiana e Declinação Magnética

**Simulador Astronômico 2D/3D (100% Offline) + Kit Gnômon 3D (FabLab) para Ensino Superior e Transposição Didática no Ensino Médio**

![FCT/UNESP · Presidente Prudente](https://img.shields.io/badge/FCT%2FUNESP-Presidente%20Prudente-0F4C81?style=for-the-badge)
![HTML5 · 100% Offline](https://img.shields.io/badge/HTML5-100%25%20Offline-059669?style=for-the-badge)
![Kit 3D · .STL FabLab](https://img.shields.io/badge/Kit%203D-.STL%20FabLab-D97706?style=for-the-badge)
![BNCC · EM13CNT204 · 301 · 302](https://img.shields.io/badge/BNCC-EM13CNT204%20%C2%B7%20301%20%C2%B7%20302-1E293B?style=for-the-badge)
[![GitHub Pages · Online](https://img.shields.io/badge/GitHub%20Pages-Online-0284C7?style=for-the-badge)](https://mkdv13.github.io/simulador-gnomon/)

[**🔗 Abrir Simulador Online**](https://mkdv13.github.io/simulador-gnomon/) • [**📦 Baixar Kit 3D (.ZIP)**](./kit_gnomon_fablab.zip) • [**👨‍🏫 Guia do Professor**](#-guia-do-professor) • [**🧑‍🎓 Guia do Estudante**](#-guia-do-estudante)

</div>

---

## 🎯 Sobre o Projeto e Destaques da Versão 2.0

Desenvolvido na disciplina de **Astronomia Básica** do curso de **Licenciatura em Física da FCT/UNESP (Câmpus de Presidente Prudente)**, este projeto combina um simulador interativo de alta fidelidade física com um **Kit Gnômon físico impresso em 3D no FabLab da FCT/UNESP**. A versão 2.0 ("Edição Didática FCT/UNESP") foi projetada tanto para demonstrações ao vivo no Ensino Superior quanto para oficinas investigativas e transposição didática no Ensino Médio (alinhada às habilidades `EM13CNT204`, `EM13CNT301` e `EM13CNT302` da BNCC).

> [!IMPORTANT]
> **100% Offline, Arquivo Único e Pronto para Sala de Aula:** todo o simulador roda em um único arquivo [`index.html`](./index.html) sem dependências externas ou CDNs. Em computadores e projetores (`≥ 960 px`, validado em `1366×768` e `1920×1080`), o layout fica travado em `100vh` sem rolagem interna no painel de dados, com alternância instantânea entre **Tema Escuro ("Observatório")** e **Tema Claro ("Projetor / Sala Clara")** pela tecla `T`. Em celulares (`< 960 px`), empilha-se de forma limpa para acesso direto via QR Code no pátio ou em sala.

<!--
Galeria visual sugerida: quando adicionar capturas reais na pasta assets/, substitua este comentário por uma tabela de 2 colunas com:
- assets/preview_3d.png (Domo Celeste 3D interativo — Tema Observatório)
- assets/preview_2d.png (Prancha 2D com Método Indiano e Bússola — Tema Projetor)
- assets/kit_3d.jpg (Fotografia do Kit Gnômon 3D impresso no FabLab FCT/UNESP)
-->

### Mapa de Recursos (v2.0)

| Recurso | O que permite demonstrar em aula |
| :--- | :--- |
| **Prancha 2D (`40 × 40 cm`) + Penumbra `0,53°`** | Vista superior da prancha com grade de `2 cm`, curva diurna da sombra, horas civis marcadas, borramento realista da penumbra solar (`≈ 0,53°`) e selos contextuais automáticos no palco (`Sol no Zênite`, `Sombra Invertida → Norte`, `Haste fora do prumo` e `Relógio de Sol desalinhado`). |
| **Domo Celeste 3D Interativo (`V`)** | Abóbada celeste 3D arrastável por mouse/toque em Canvas 2D puro, com horizonte graduado, Zênite `Z`, meridiano celeste, arco solar diurno, raio solar retilíneo sincronizado à ponta da haste e céu dinâmico (estrelas fixas à noite, gradiente dourado no nascer/pôr para `0° < alt < 14°` e abóbada diurna). |
| **Método Indiano (`1 → 5`, tecla `M`)** | Construção passo a passo da **Linha Meridiana (N–S Geográfico)** por círculos concêntricos (`R = 12, 15, 18 cm`), marcando `P₁` (manhã), `S_mín` (meio-dia), `P₂` (tarde), corda Leste–Oeste, ponto médio `M` e mediatriz, com `▶ Execução Guiada` e ajuste automático `Ajustar H ideal`. |
| **Comparador `3 Estações` + `Analema 12h`** | Sobreposição simultânea das curvas de sombra em `21/06`, `23/09` e `21/12` (evidenciando a inversão sazonal da sombra nos trópicos) e figura anual em "8" traçada pela ponta da sombra sempre às `12:00` civis. |
| **5 Datas Canônicas + Barra de 12 Meses + 2 Zênites** | Presets com atalhos `1`–`5` (`20/03`, `21/06`, `23/09`, `21/12` e `Sol no Zênite`, com rótulos de estação adaptados ao hemisfério), faixa compacta `Jan`–`Dez` para saltar mês a mês ao vivo e alternância automática entre as **duas passagens anuais pelo Zênite** em cidades intertropicais (em Presidente Prudente: `08/01` ↔ `03/12`). |
| **Tempo Civil vs. Tempo Solar Verdadeiro** | Decomposição explícita entre hora civil, hora solar verdadeira e horário do Meio-Dia Solar (`N`), exibindo atraso longitudinal `Δt_long` (`+25,6 min` em Pres. Prudente vs. `λ₀ = -45° W`) e Equação do Tempo (`EoT`). |
| **Visão Lateral + Desvio Vertical `θ` da Haste** | Corte trigonométrico em tempo real (`tan(h) = H / S`) com altura `H` ajustável (`10,0` a `30,0 cm`), simulação de haste fora do prumo (`θ` de `-5,0°` a `+5,0°`) mostrando o erro sistemático em `h_med` e botão `90° (3D)` para zerar a inclinação. |
| **Bússola, Mini-Globo e `Erro Relógio de Sol`** | Sobreposição da agulha magnética (`B`), regra prática `Az_geo = Az_mag + δ`, 5 cidades de referência (`Pres. Prudente/SP`, `Salvador/BA`, `Rio Branco/AC`, `Macapá/AP`, `Lisboa`) + coordenadas customizadas (`Editar φ / λ`), deriva secular (`1950–2026`), Mini-Globo com `S_mag` junto a `N_geo` e simulação do erro sistemático (`~1h23min`) ao alinhar um relógio de sol sem corrigir a declinação (`E`). |
| **🧪 5 Desafios POE & Missões Interativas (`0/5`)** | Modal pedagógico híbrido no ciclo **Prever → Observar → Explicar** com `▶ Demonstrar (Professor)` (automações prontas no projetor), `🎯 Fazer Missão (Aluno)` (validação automática em tempo real, barra HUD com `💡 Dica` e progresso salvo em `localStorage`) e quadro de **Alfabetização Crítica**. |

---

## 🧭 Guias Interativos, Kit 3D e Documentação Técnica

<a id="-guia-do-professor" name="-guia-do-professor"></a>
<details open>
<summary><strong>👨‍🏫 Guia do Professor — Roteiro de Uso em Sala de Aula</strong></summary>

### Preparação rápida (30 segundos)

1. Abra o simulador online ou o arquivo local [`index.html`](./index.html) (não precisa de internet após o download).
2. Pressione `T` (ou clique em `☀️ Claro` / `🌙 Escuro` no cabeçalho) para escolher o contraste ideal da sala: **Tema Escuro ("Observatório")** para salas escurecidas/noturnas ou **Tema Claro ("Projetor / Sala Clara")** para projetores em ambientes iluminados.
3. Pressione `F` para colocar em **Tela Cheia**. Todo o painel de telemetria, corte lateral, relógio solar e controles permanece visível sem barras de rolagem.
4. Em **aulas noturnas, turmas de EJA ou dias nublados**, use o simulador como laboratório virtual completo antes ou em substituição à tomada de dados no pátio.

### Roteiro de demonstração guiada no projetor (10–15 min)

1. **Cenário inicial (Presidente Prudente, `23/09`, `H = 15,0 cm`):** mostre a prancha 2D e pressione `Espaço` (`1×` ou `3×`) para acompanhar a sombra percorrendo a prancha ao longo do dia enquanto o corte lateral atualiza `h = arctan(H / S)`.
2. **Meio-Dia Solar vs. 12:00 civis (`N`):** pressione `N` para saltar exatamente a `S_mín` (`12:18` em `23/09`) e destaque na faixa de tempo a soma do atraso longitudinal (`+25,6 min`) com a Equação do Tempo (`EoT`).
3. **Construção da Linha Meridiana sem bússola (`M`):** pressione `M` repetidamente (ou clique em `▶ Execução Guiada` na barra do Método Indiano) para percorrer `1. Círculo` → `2. P₁ (Manhã)` → `3. S_mín (Meio-Dia)` → `4. P₂ (Tarde)` → `5. Meridiana N–S`, revelando o eixo Norte–Sul Geográfico Verdadeiro.
4. **Sombra na zona intertropical (`1`–`5` e barra `Jan`–`Dez`):** ative `3 Estações` e alterne entre `2` (`21/06 Inverno`), `3` (`23/09 Primavera`), `4` (`21/12 Verão`, destacando o selo `🧭 Sombra Invertida → Norte`) e `5` (`Sol no Zênite` — clique duas vezes para mostrar as duas datas anuais: `08/01` e `03/12`). Depois salte mês a mês em `Jan`–`Dez` ou troque para `Lisboa (+38,7° N)` para comparar com o Hemisfério Norte.
5. **Conexão 2D → 3D (`V`):** pressione `V` para abrir o **Domo Celeste 3D**, arraste a câmera para mostrar o raio luminoso retilíneo passando pela ponta da haste e dê duplo clique (ou clique em `Vista Padrão`) para restaurar o enquadramento.
6. **Bússola, Declinação e Erro no Relógio de Sol (`B` e `E`):** pressione `B` para sobrepor a bússola à Linha Meridiana (`δ_mag ≈ -20,8° W` em 2026), abra a aba `Bússola, Polos e Declinação` para arrastar a deriva secular (`1950–2026`) observando o Mini-Globo (`S_mag` perto de `N_geo`), e pressione `E` para evidenciar o erro sistemático de `~1h23min` em um relógio de sol sem correção.
7. **Por que imprimir o Kit 3D? (`Desvio θ`):** volte à aba `Local, Data e Gnômon`, deslize `Desvio θ` para `+5,0°` para mostrar o erro de `~4°` no corte lateral e clique em `90° (3D)` para demonstrar o ganho do encaixe ortogonal rígido do FabLab.

### Usando os 5 Desafios POE em sala

Clique no botão âmbar **`🧪 Desafios POE`** no cabeçalho para abrir os cinco roteiros estruturados no ciclo **POE (Prever → Observar → Explicar)**:

- Leia a pergunta **Prever** com a turma e faça uma **pausa de 3 a 5 segundos** (ou votação rápida de mão levantada) antes de exibir o fenômeno.
- Clique em **`▶ Demonstrar (Professor)`** para o simulador configurar o cenário automaticamente e conduzir a observação ao vivo no projetor.
- Expanda **`▸ Explicar (Física do fenômeno)`** apenas após a turma formular suas próprias conclusões a partir dos dados observados.

> [!TIP]
> **Dicas de ouro para o docente:** pressione `R` (ou clique em `Reset`) entre uma turma e outra para restaurar instantaneamente `Pres. Prudente/SP`, `23/09/2026`, `H = 15,0 cm` e `θ = 0,0°`. Caso algum atalho de teclado (`Espaço`, `M`, `N`, `T`) não responda após ajustar um slider ou campo numérico, clique uma vez em qualquer área neutra fora do controle para devolver o foco à janela.

</details>

<a id="-guia-do-estudante" name="-guia-do-estudante"></a>
<details>
<summary><strong>🧑‍🎓 Guia do Estudante — Missões Interativas (0/5) e Prática no Pátio</strong></summary>

### Como jogar as 5 Missões Interativas (`0/5 → 5/5`)

Abra o simulador no celular ou computador, clique em **`🧪 Desafios POE`** no topo e escolha **`🎯 Fazer Missão (Aluno)`** em qualquer desafio. Uma barrinha discreta aparecerá na base da prancha com seu objetivo e o botão **`💡 Dica`**. Assim que você resolver o problema manipulando os controles reais do simulador, a missão é validada automaticamente e salva no seu navegador até completar `5/5`.

| # | Missão | Desafio Investigativo | Conceito Físico Dominado |
| :---: | :--- | :--- | :--- |
| **1** | **O Meio-Dia que Não É às 12h00** | Encontrar o Meio-Dia Solar Verdadeiro (`S_mín`) de `23/09` em Pres. Prudente partindo das `09:00`. | Atraso longitudinal (`Δt_long`) + Equação do Tempo (`EoT`). |
| **2** | **A Armadilha Intertropical** | Fazer a sombra ao meio-dia em Pres. Prudente apontar para o **Norte Geográfico**. | Culminação solar ao Sul do Zênite entre os trópicos (`φ = -22,12° S`). |
| **3** | **Norte Verdadeiro Sem Bússola** | Construir a Linha Meridiana completa (`Etapa 5` com `P₁` e `P₂` válidos no Método Indiano). | Simetria diurna da altura solar e mediatriz da corda Leste–Oeste. |
| **4** | **A Bússola "Mentirosa"** | Ativar `Erro Relógio de Sol` e recuar o ano magnético para `≤ 1970`. | Declinação magnética (`δ_mag`), deriva secular e erro de `15°/h`. |
| **5** | **Engenharia do Kit 3D** | Inclinar a haste em pelo menos `±4°` (`Desvio θ`), observar o erro no corte lateral e corrigir com `90° (3D)`. | Propagação de erro angular em `h = arctan(H / S)` e controle experimental. |

### Passo a passo da prática real no pátio

1. **Nivelar a prancha:** apoie a prancha (`40 × 40 cm` ou o disco graduado do Kit 3D) em local ensolarado e plano, conferindo o nivelamento com nível de bolha (ou app de celular) e fixando a folha com círculos concêntricos (`R = 12, 15, 18 cm`).
2. **Garantir verticalidade (`90°`):** encaixe a haste no furo central do Kit 3D (ou confira com esquadro em duas direções perpendiculares).
3. **Registrar `P₁`, `S_mín` e `P₂`:** marque na folha o ponto `P₁` pela manhã quando a ponta da sombra (ou o ponto luminoso do disco pinhole) cruzar o círculo `R`, anote a sombra mínima `S_mín` perto do meio-dia solar e marque `P₂` à tarde ao tocar novamente o mesmo círculo `R`.
4. **Traçar a Linha Meridiana:** ligue `P₁` a `P₂` (direção Leste–Oeste), encontre o ponto médio `M` e trace a perpendicular passando pelo pé do gnômon — esse é o eixo **Norte–Sul Geográfico Verdadeiro**.
5. **Confrontar com a bússola:** só depois de pronta a Linha Meridiana, posicione a bússola sobre o eixo traçado e meça o ângulo de desvio entre o Norte Magnético e o Norte Geográfico.

> [!WARNING]
> **Cuidado com a bússola sem correção!** Em Presidente Prudente/SP, a agulha magnética aponta cerca de `20,8°` para **Oeste** do Norte Geográfico (`δ_mag ≈ -20,8°` em 2026). Alinhar um relógio de sol ou um mapa apenas pela bússola, sem aplicar `Az_geo = Az_mag + δ`, gera um erro sistemático superior a `1h20min` na leitura das horas!

</details>

<details>
<summary><strong>🖨️ Kit Gnômon 3D (FabLab FCT/UNESP) e Alternativa de Baixo Custo</strong></summary>

### Peças impressas em 3D (PLA / PETG não ferromagnético)

O kit físico foi modelado em CAD paramétrico pela equipe e impresso no **FabLab da FCT/UNESP** utilizando filamento **PLA/PETG** (polímero não ferromagnético, garantindo zero interferência sobre a agulha da bússola). O pacote [`kit_gnomon_fablab.zip`](./kit_gnomon_fablab.zip) contém os arquivos `.STL` prontos para fatiamento, os modelos `.STEP` editáveis e o script gerador:

- **Base circular graduada com disco giratório** (`01_base_circular_graduada.stl`): permite alinhar referências angulares e medir diretamente a declinação magnética sobre a Linha Meridiana.
- **Berço-guia dedicado para bússola** (`03_berco_guia_bussola.stl`): posiciona a bússola escolar alinhada ao eixo de referência sem folgas.
- **Haste vertical rígida a `90°` (`104 mm`)** (`02_gnomon_vertical.stl` e ponteira fina `02a_gnomon_ponta_fina.stl`): encaixe central usinado/impresso que elimina inclinações involuntárias.
- **Disco pinhole** (`02b_gnomon_disco_pinhole.stl`): substitui a ponta opaca por um pequeno orifício que projeta um **ponto luminoso nítido** no centro da sombra, superando o borramento causado pelo diâmetro angular solar (`≈ 0,53°`).

| Gnômon 3D Montado | Aparato Completo (Peças + Pinhole) | Base Giratória com Bússola |
| :---: | :---: | :---: |
| ![Gnômon 3D montado](./assets/gnomon_basico.jpeg) | ![Aparato completo do Kit 3D](./assets/aparato_completo.jpeg) | ![Base giratória com bússola no berço-guia](./assets/base_com_bussola.jpeg) |

### Comparativo: Controle de Incertezas no Pátio

| Incerteza experimental no pátio | Como o Kit 3D FabLab resolve | Adaptação de baixo custo (escolas sem impressora 3D) |
| :--- | :--- | :--- |
| **Haste fora do prumo (`θ ≠ 0°`)** | Furo central com encaixe rígido a `90°` para a haste de `104 mm`. | Prancha de MDF/papelão rígido (`40 × 40 cm`) + vareta de madeira alinhada com esquadro escolar em dois eixos ortogonais. |
| **Borramento da ponta pela penumbra (`0,53°`)** | **Disco pinhole** acoplado ao topo da haste projeta ponto luminoso centralizado e fácil de marcar com lápis. | Pequeno cartão perfurado (furo de `2–3 mm`) preso na ponta de uma vareta fina ou uso de fio de prumo com nó. |
| **Desalinhamento da bússola e interferência metálica** | Corpo 100% em PLA/PETG não ferromagnético + **berço-guia** acoplado ao disco giratório graduado. | Prancha sem pregos ou parafusos de ferro/aço perto do centro + transferidor escolar alinhado à Linha Meridiana traçada na folha A3. |
| **Nivelamento do piso no pátio** | Base plana rígida aferida com nível de bolha antes do início das marcas. | Calços de papel dobrado sob a prancha de MDF/papelão verificados com nível de bolha ou aplicativo de inclinômetro no celular. |

### Como baixar e imprimir no FabLab

1. Faça o download de [**`kit_gnomon_fablab.zip`**](./kit_gnomon_fablab.zip) (ou abra o botão **`Kit FabLab 3D`** dentro do próprio simulador).
2. Extraia os arquivos `.STL` da pasta `out_gnomon_prudente/`.
3. Fatie em PLA ou PETG (altura de camada `0,20 mm`, preenchimento `15–20%`, sem necessidade de peças metálicas) e imprima.

</details>

<details>
<summary><strong>⌨️ Atalhos de Teclado Completos (Modo Apresentação)</strong></summary>

Todos os atalhos abaixo correspondem diretamente ao controlador de teclado do [`index.html`](./index.html) v2.0 (também consultáveis ao vivo pressionando `?`):

| Tecla | Ação no Simulador |
| :---: | :--- |
| `Espaço` | Iniciar / Pausar (`▶ Play` / `❚❚ Pause`) a passagem do tempo |
| `N` | Ir exatamente ao **Meio-Dia Solar Verdadeiro** da data atual |
| `M` | Ativar o **Método Indiano** e avançar sequencialmente pelas etapas (`1 → 5`) |
| `B` | Ligar / Desligar a camada de **Bússola e Declinação Magnética** |
| `E` | Ligar / Desligar a simulação de **Erro de Relógio de Sol** (alinha em 2D com bússola ativa) |
| `V` | Alternar entre **Prancha 2D** e **Domo Celeste 3D** |
| `T` | Alternar entre **Tema Escuro ("Observatório")** e **Tema Claro ("Projetor")** |
| `1` | Selecionar preset **`20/03`** (Equinócio de Outono no Hem. Sul / Primavera no Hem. Norte) |
| `2` | Selecionar preset **`21/06`** (Solstício de Inverno no Hem. Sul / Verão no Hem. Norte) |
| `3` | Selecionar preset **`23/09`** (Equinócio de Primavera no Hem. Sul — padrão inicial da prática) |
| `4` | Selecionar preset **`21/12`** (Solstício de Verão no Hem. Sul / Inverno no Hem. Norte) |
| `5` | Selecionar **`Sol no Zênite`** (clicar/pressionar novamente alterna entre as 2 datas anuais em cidades intertropicais) |
| `R` | **Resetar** para o padrão (`Pres. Prudente/SP`, `23/09/2026`, `H = 15,0 cm`, `θ = 0,0°`) |
| `F` | Alternar modo **Tela Cheia** (projetor) |
| `?` | Abrir modal **Atalhos do Apresentador** |
| `Esc` | Fechar qualquer modal aberto (`Desafios POE`, `Sobre / Créditos`, `Kit FabLab 3D` ou `Atalhos`) |

</details>

<details>
<summary><strong>📐 Fundamentação Física, Equações e Limites do Modelo</strong></summary>

### Algoritmos e equações do motor físico (`window.GnomonPhysics`)

- **Efemérides Solares (NOAA / Jean Meeus):** a partir da Data Juliana (`JD`) e dos séculos julianos (`T`), o simulador calcula a longitude média geométrica, anomalia média, equação do centro, obliquidade da eclíptica (`ε`), declinação solar (`δ_sol`) e a **Equação do Tempo (`EoT`)**.
- **Nascer e Pôr do Sol com refração atmosférica:** determinados por bissecção para altura geométrica padrão de `-0,833°` (refração atmosférica média no horizonte + semidiâmetro solar aparente de `0,2665°`, totalizando diâmetro solar de `≈ 0,533°` usado no cálculo da penumbra `ΔS_pen`).
- **Tempo Civil vs. Tempo Solar Verdadeiro:**
  - Correção longitudinal: `Δt_long = 4 · (λ₀ − λ)` (em minutos, com `λ₀ = fuso × 15°`; para Presidente Prudente, `λ₀ = -45°` e `λ = -51,41°` resultam em `Δt_long ≈ +25,6 min`).
  - Tempo Solar Verdadeiro: `TST = t_civil − Δt_long + EoT`.
  - Horário civil do Meio-Dia Solar: `t_meio_dia = 720 + Δt_long − EoT` (em minutos após `00:00`).
- **Trigonometria do Gnômon e Erro de Verticalidade (`θ`):**
  - Para haste vertical perfeita (`θ = 0°`): `tan(h) = H / S`, logo `h = arctan(H / S)`.
  - Para haste inclinada de `θ` no plano vertical da sombra: `S_med = H · sen(θ) + H · cos(θ) / tan(h)`, evidenciando o desvio sistemático `erro = arctan(H / S_med) − h`.
- **Declinação Magnética e Relógio de Sol:**
  - Conversão de azimute magnético para geográfico: `Az_geo = Az_mag + δ` (com `δ < 0` para Oeste e `δ > 0` para Leste).
  - Erro temporal aproximado em um relógio de sol alinhado sem correção: `Δt_erro ≈ |δ| × 4 min/°` (equivalente a `|δ| ÷ 15°/h`; para `-20,8° W`, resulta em `≈ 1h23min`).
  - Variação secular (`1950–2026`): interpolação linear local ancorada em valores de referência **WMM2025** para as 5 cidades cadastradas (`Pres. Prudente/SP`, `Salvador/BA`, `Rio Branco/AC`, `Macapá/AP` e `Lisboa`).

> [!NOTE]
> **Alfabetização Crítica — Limites do Modelo:** todo modelo científico opera sob hipóteses simplificadoras que devem ser debatidas com os estudantes:
> 1. **Horizonte plano ideal:** não modela relevo local, árvores ou edificações do pátio escolar.
> 2. **Refração atmosférica média padrão (`-0,833°`):** desconsidera variações locais de temperatura, pressão atmosférica e altitude.
> 3. **Deriva geomagnética linear local (WMM2025):** aproxima a taxa anual de variação da declinação entre `1950` e `2026` como constante para cada cidade de referência.
> 4. **Haste fina ideal:** ignora a espessura física da haste (no pátio real, a espessura e a penumbra de `0,53°` são mitigadas pelo disco pinhole e pelo encaixe rígido de `90°` do Kit 3D).

</details>

<details>
<summary><strong>📚 Como Citar este Recurso (ABNT e BibTeX)</strong></summary>

### Referência em formato ABNT

```text
GOUVEIA, A. N.; VIEIRA, M. K. D. Simulador Interativo de Gnômon, Linha Meridiana e Declinação Magnética. Disciplina de Astronomia Básica (Prof. Fernando Carlos Rodrigues Pinto), Licenciatura em Física, FCT/UNESP Presidente Prudente, 2026. Disponível em: https://mkdv13.github.io/simulador-gnomon/
```

### Entrada BibTeX

```bibtex
@misc{gouveia_vieira_2026_gnomon,
  author       = {Gouveia, Artur Novaes and Vieira, Matheus Kennedy Duarte},
  title        = {Simulador Interativo de Gnômon, Linha Meridiana e Declinação Magnética (v2.0 — Edição Didática FCT/UNESP)},
  year         = {2026},
  howpublished = {Recurso Educacional Aberto (HTML5/JS + Kit 3D FabLab), Disciplina de Astronomia Básica (Prof. Fernando Carlos Rodrigues Pinto), Licenciatura em Física, FCT/UNESP, Câmpus de Presidente Prudente},
  url          = {https://mkdv13.github.io/simulador-gnomon/},
  note         = {Repositório aberto com simulador offline 2D/3D e arquivos .STL/.STEP do Kit Gnômon 3D}
}
```

</details>

---

## 📂 Estrutura do Repositório

```text
simulador-gnomon/
├── assets/
│   ├── aparato_completo.jpeg   # Foto do aparato completo do Kit 3D (peças + disco pinhole)
│   ├── base_com_bussola.jpeg   # Foto da base giratória com bússola no berço-guia
│   └── gnomon_basico.jpeg      # Foto do gnômon 3D montado
├── index.html              # Simulador v2.0 completo (2D + Domo 3D, 5 Desafios POE, Temas Escuro/Claro, 100% offline)
├── kit_gnomon_fablab.zip   # Pacote completo do Kit Gnômon 3D (peças .STL, .STEP e script gerador paramétrico)
└── README.md               # Documentação didática, guias do professor e do estudante, fundamentação e citação
```

## 👥 Autores e Créditos

- **Autores:** Artur Novaes Gouveia & Matheus Kennedy Duarte Vieira
- **Disciplina e Orientação:** Astronomia Básica — **Prof. Fernando Carlos Rodrigues Pinto**
- **Instituição:** Licenciatura em Física — Faculdade de Ciências e Tecnologia (**FCT/UNESP**), Câmpus de Presidente Prudente (2026)
- **Fabricação Digital:** Kit Gnômon 3D projetado pela equipe e impresso no **FabLab FCT/UNESP**

### 🤝 Agradecimentos e Inspirações

* **Otavio de Souza Leocadio** — colega da disciplina de Astronomia Básica (FCT/UNESP), autor do simulador *Engenheiro de Calendários: Máquina do Tempo Orbital*, cujo trabalho serviu de inspiração para refinamentos estéticos do tema escuro (Observatório), HUDs flutuantes e organização dos desafios investigativos (Ciclo POE) na versão 2.0.
