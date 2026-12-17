# ☀️ Simulador de Gnômon, Linha Meridiana e Declinação Magnética

Simulador interativo em HTML5/JS e kit físico impresso em 3D (FabLab) desenvolvidos para a disciplina de **Astronomia Básica** (Licenciatura em Física — **FCT/UNESP, Presidente Prudente**) com foco em transposição didática para o Ensino Médio.

🔗 **[Abrir Simulador Interativo](https://mkdv13.github.io/simulador-gnomon/)**  
📦 **[Baixar Kit Gnômon 3D — Arquivos `.STL` (`kit_gnomon_fablab.zip`)](./kit_gnomon_fablab.zip)**

---

## 🎯 O que o simulador faz

* **Cálculo solar real (NOAA/Meeus):** posição do Sol, altura angular `h = arctan(H / S)`, azimute, nascer/pôr do Sol com refração atmosférica padrão (`-0,833°`) e projeção da sombra com opção de penumbra solar (`~0,53°`).
* **Prancha 2D + Domo Celeste 3D interativo:** alterne entre a vista superior da prancha (`40 × 40 cm`) e a abóbada celeste 3D arrastável (mouse/toque), visualizando horizonte, Zênite, meridiano celeste, arco solar diurno e raio luminoso retilíneo sincronizados em tempo real.
* **Método dos Círculos Concêntricos (Método Indiano):** construção guiada passo a passo (`P₁` matutino → sombra mínima `S_mín` → `P₂` vespertino → corda Leste–Oeste → **Linha Meridiana**).
* **Comparador "3 Estações" e "Analema 12h":** sobreponha simultaneamente as trajetórias da sombra em **21/06**, **23/09** e **18/12** na prancha ou plote o "8" anual formado pela sombra sempre às `12:00` civis.
* **Tempo Civil vs. Tempo Solar Verdadeiro:** decomposição explícita do atraso longitudinal (`+25,6 min` em Presidente Prudente em relação a `45° W`) e da Equação do Tempo (`EoT`).
* **Sombra na zona intertropical (`φ = -22°07'04" S`):** presets prontos para comparar **Equinócio (23/09 — sombra ao Sul)**, **Solstício de Verão (18/12 — sombra curta ao Norte)**, **Inverno (21/06)** e **Sol no Zênite (~02/12)**.
* **Simulador de desvio vertical (`θ` de `-5°` a `+5°`):** demonstra no corte lateral o erro sistemático causado por uma haste fora do prumo — e como o encaixe central de `90°` do Kit 3D elimina esse erro.
* **Bússola e Declinação Magnética:** sobreposição da agulha magnética sobre a Linha Meridiana, regra prática de correção (`Az_geo = Az_mag + δ`), variação espacial (cidades de referência), deriva secular (`1950–2026`) e simulação do **erro sistemático (> 1h20min)** ao alinhar um Relógio de Sol sem corrigir a declinação (`≈ -20,8° W`).
* **100% offline e responsivo:** arquivo único `index.html`, sem dependências externas, projetado para telas 16:9 em sala de aula e acesso via celular (QR Code).

---

## ⌨️ Atalhos de teclado (modo apresentação)

| Tecla | Ação |
| :---: | :--- |
| `Espaço` | Play / Pause da passagem do tempo |
| `N` | Ir direto ao Meio-Dia Solar Verdadeiro |
| `M` | Ativar Método Indiano / avançar etapas (1 → 5) |
| `B` | Liga / Desliga bússola e declinação magnética |
| `E` | Liga / Desliga simulação de Erro de Relógio de Sol |
| `V` | Alternar entre Prancha 2D e Domo Celeste 3D |
| `1` `2` `3` `4` | Presets de data: `23/09`, `18/12`, `21/06` e `Sol no Zênite` |
| `F` | Tela cheia |
| `R` | Resetar para o padrão (Presidente Prudente, `23/09`, `H = 15 cm`) |
| `?` / `Esc` | Abrir tabela de atalhos / Fechar janelas |

---

## 🖨️ Kit Gnômon 3D — FabLab FCT/UNESP

O modelo tridimensional foi projetado pela equipe e impresso em **PLA/PETG** (filamento não ferromagnético, sem interferência sobre a agulha magnética) no **FabLab da FCT/UNESP**:

* **Disco giratório graduado** com encaixe dedicado para bússola (permite confrontar o Norte Magnético com a Linha Meridiana ou compensar a declinação local diretamente no disco).
* **Furo central a 90°** para acoplar o pedestal/haste do gnômon, eliminando erros de verticalidade na prática de pátio.
* **Replicação aberta:** basta baixar o [`kit_gnomon_fablab.zip`](./kit_gnomon_fablab.zip), fatiar os arquivos `.STL` e imprimir no FabLab. Para escolas sem impressora 3D, toda a atividade pode ser replicada com prancha de MDF/papelão (`40 × 40 cm`), vareta de madeira (`15–25 cm`), esquadro, barbante e régua.

---

## 📂 Arquivos do repositório

* `index.html` — Simulador web autônomo (2D + Domo Celeste 3D, sem dependências externas).
* `kit_gnomon_fablab.zip` — Conjunto completo de peças `.STL` do kit 3D.

---

## 👥 Autores

**Grupo 2 — Aula 03 (Astronomia Básica)**  
* Artur Novaes Gouveia  
* Matheus Kennedy Duarte Vieira  

**Docente:** Prof. Fernando Carlos Rodrigues Pinto  
**Instituição:** Faculdade de Ciências e Tecnologia — UNESP, Câmpus de Presidente Prudente (2026)