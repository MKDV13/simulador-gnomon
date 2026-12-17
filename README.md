# RECURSO DIDÁTICO PARA O ENSINO MÉDIO

## Oficina Investigativa: Do Gnômon à Bússola — Orientação Geográfica, Tempo Solar e Declinação Magnética

**Instituição:** Universidade Estadual Paulista “Júlio de Mesquita Filho” (FCT/UNESP – Presidente Prudente)

**Disciplina:** Astronomia Básica – Prof. Fernando Carlos Rodrigues Pinto

**Grupo 2:** Artur Novaes Gouveia e Matheus Kennedy Duarte Vieira

**Público-alvo:** Estudantes do Ensino Médio (1ª a 3ª série)

**Duração sugerida:** 2 a 4 aulas (interdisciplinar: Física, Geografia e Matemática)

## 1. Objetivos de Aprendizagem

Ao final da atividade, espera-se que o estudante do Ensino Médio seja capaz de:

* **Compreender o funcionamento do gnômon** como instrumento astronômico de observação do movimento aparente do Sol, relacionando o comprimento da sombra mínima ($S_{\min}$) ao instante do **Meio-Dia Solar Verdadeiro**.

* **Determinar experimentalmente a Linha Meridiana** (eixo Norte–Sul Geográfico Verdadeiro) utilizando o Método dos Círculos Concêntricos (Método Indiano), sem depender de bússola ou GPS.

* **Aplicar trigonometria plana** ($\tan h = H / S_{\min}$) para calcular a altura angular do Sol ($h$) e discutir fontes reais de incerteza experimental (penumbra solar, nivelamento e leitura de escala).

* **Diferenciar Tempo Civil e Tempo Solar Verdadeiro**, explicando por que o meio-dia solar em Presidente Prudente não coincide com as 12h00 do relógio oficial.

* **Distinguir Polos Geográficos de Polos Magnéticos** e medir a **declinação magnética local** ($\delta_{\text{mag}} \approx -20,8^\circ\text{ W}$), compreendendo como corrigir a leitura de uma bússola e como alinhar corretamente um Relógio de Sol.

* **Superar a concepção alternativa** de que a sombra ao meio-dia aponta sempre para o Norte, reconhecendo que na zona intertropical (como em Presidente Prudente, $\varphi \approx -22^\circ 07'\text{ S}$) o sentido da sombra muda ao longo do ano.

## 2. Materiais e Procedimento

O recurso foi planejado em **formato híbrido e replicável**, combinando um kit físico autoral impresso em 3D no FabLab da FCT/UNESP, uma versão alternativa de baixo custo para escolas sem impressora 3D e um simulador digital aberto.

### 2.1. Materiais Necessários

* **Via A — Kit Gnômon 3D Autoral (Divulgação do FabLab FCT/UNESP):**

  * Modelo 3D desenvolvido pela própria equipe e impresso no **FabLab da FCT/UNESP** em filamento não ferromagnético (**PLA/PETG**), o que evita qualquer interferência magnética sobre a agulha da bússola.

  * **Estrutura da peça:** base com **disco giratório** graduado, contendo um **encaixe dedicado para bússola** (para alinhar referências ou ler o desvio magnético diretamente sobre o disco) e um **furo central** onde é acoplado o **pedestal/haste vertical do gnômon**, garantindo ortogonalidade de $90^\circ$ sem improvisos.

  * **Acesso aberto:** o pacote completo com todos os arquivos `.STL` (`kit_gnomon_fablab.zip`) é disponibilizado gratuitamente para download dentro do próprio simulador web, incentivando outros licenciandos e professores a utilizarem o FabLab da faculdade para fabricar seus próprios kits didáticos.

* **Via B — Versão de Baixo Custo (Extensão / Escolas Públicas):**

  * 1 prancha plana rígida de MDF ou papelão denso ($\approx 40 \times 40\text{ cm}$);

  * 1 haste reta de madeira ou canudo rígido de comprimento conhecido ($H = 15,0\text{ a }25,0\text{ cm}$);

  * 1 esquadro de $90^\circ$ ou fio de prumo para garantir a verticalidade;

  * 1 barbante, 1 alfinete/percevejo e lápis (ou compasso) para traçar círculos concêntricos;

  * 1 régua milimetrada de $30\text{ cm}$, fita adesiva e 1 bússola magnética comercial.

* **Apoio Digital (para aulas noturnas, dias nublados ou extensão conceitual):**

  * **Simulador Interativo do Gnômon (HTML5/JS):** hospedado em página web aberta (acessível via QR Code no celular ou em projetor, funcionando também offline após carregado), contendo a simulação solar real, o Método Indiano passo a passo, a camada de bússola/declinação magnética e o botão de download do `kit_gnomon_fablab.zip`.

### 2.2. Procedimento Passo a Passo

1. **Etapa 1 — Problematização (15 min):**
   O professor apresenta uma bússola comum e propõe a questão disparadora: *"A bússola aponta exatamente para o Norte Geográfico? Como encontrar o Norte verdadeiro usando apenas uma vareta e o Sol?"*

2. **Etapa 2 — Montagem e Método dos Círculos Concêntricos (prática no pátio ou via simulador):**

   * Apoiar o kit 3D (ou a prancha de MDF/papelão) em superfície plana e ensolarada, verificando o nivelamento horizontal. No kit 3D, encaixar o pedestal/haste no furo central do disco giratório (garantindo $90^\circ$); na versão de baixo custo, conferir a verticalidade com esquadro/prumo e medir a altura $H$.

   * Traçar de 2 a 3 círculos concêntricos ($R_1, R_2$) centrados na base do gnômon.

   * **Manhã (entre 09h30 e 11h00):** marcar o ponto $P_1$ no instante em que a ponta da sombra tocar um dos círculos $R_i$ e anotar a hora civil $t_1$.

   * **Meio-dia solar (próximo a 12h15–12h25 em Presidente Prudente no equinócio):** acompanhar o encurtamento da sombra, marcar o ponto de sombra mínima ($S_{\min}$) e registrar a hora civil.

   * **Tarde (entre 13h30 e 15h00):** marcar o ponto $P_2$ quando a sombra voltar a tocar o mesmo círculo $R_i$ e anotar $t_2$.

   * Unir $P_1$ a $P_2$ (segmento paralelo ao eixo Leste–Oeste), localizar o ponto médio $M$ e traçar a perpendicular passando por $M$ e pela base do gnômon: esta é a **Linha Meridiana (Norte–Sul Geográfico)**.

3. **Etapa 3 — Cálculo da Altura Solar e Medição da Declinação Magnética (Uso do Disco Giratório):**

   * Calcular a altura solar máxima experimental: $h_{\exp} = \arctan(H / S_{\min})$.

   * **Confronto com a bússola:** com a Linha Meridiana definida pelo Sol, acoplar a bússola no encaixe dedicado do disco giratório (ou posicioná-la sobre a linha na prancha de MDF) e medir o ângulo de desvio ($\delta_{\exp}$) entre o Norte Geográfico e a agulha magnética.

   * **Demonstração de correção:** mostrar aos estudantes que, para alinhar o disco ao Norte Geográfico usando apenas a bússola, é necessário girar o disco compensando a declinação local ($\approx 20,8^\circ\text{ W}$ em Presidente Prudente), e não alinhar a agulha diretamente ao $0^\circ$.

4. **Etapa 4 — Extensão com Simulador e Proposta de Relógio de Sol:**

   * Utilizar o simulador para comparar a direção da sombra em Presidente Prudente em diferentes datas (Equinócio de 23/09, Solstício de 18/12 e Dia sem Sombra/Zênite) e observar a variação espacial e temporal da declinação magnética.

   * Como fechamento opcional, construir um **Relógio de Sol Horizontal ou Equatorial** em papelão, alinhando sua base pela Linha Meridiana obtida e inclinando o estilo/gnômon em um ângulo igual à latitude local ($\approx 22^\circ$ em Presidente Prudente).

## 3. Questões de Discussão e Verificação da Aprendizagem

1. **Trigonometria e Incerteza Experimental:**

   *Com base na altura da haste* $H$ *e no comprimento da sombra mínima* $S_{\min}$ *medidos pela equipe, calcule a altura angular do Sol (*$h_{\exp}$*). Quais fatores físicos do experimento podem causar pequenas diferenças entre o valor medido e o valor das efemérides astronômicas?*

   > *Expectativa de resposta:* Aplicação de $h_{\exp} = \arctan(H/S_{\min})$ e identificação de fontes reais como a penumbra solar (devido ao diâmetro angular do Sol, $\sim 0,53^\circ$), pequenos erros de nivelamento da prancha/verticalidade da haste e precisão da régua.

2. **Tempo Solar vs. Tempo Civil:**

   *Por que o instante de sombra mínima (meio-dia solar verdadeiro) em Presidente Prudente não ocorre exatamente às 12h00 do relógio civil?*

   > *Expectativa de resposta:* Porque o relógio segue o fuso de Brasília ($45^\circ\text{ W}$), enquanto Presidente Prudente está a $\approx 51,41^\circ\text{ W}$, gerando um atraso longitudinal de $\approx +25,6\text{ min}$ ($6,41^\circ \times 4\text{ min/}^\circ$), somado à Equação do Tempo (variação anual devida à órbita elíptica e inclinação do eixo terrestre).

3. **Direção da Sombra na Zona Intertropical:**

   *Um colega afirma que "no Hemisfério Sul, a sombra ao meio-dia aponta sempre para o Norte". Usando a latitude de Presidente Prudente (*$\approx -22^\circ 07'\text{ S}$*) e os dados do simulador, essa afirmação está correta? Justifique.*

   > *Expectativa de resposta:* Não. Por estar entre o Equador e o Trópico de Capricórnio, o Sol culmina ao Norte no outono/inverno/equinócios (projetando sombra para o **Sul**) e culmina ligeiramente ao Sul do zênite próximo ao solstício de dezembro (projetando sombra curta para o **Norte**), além de passar exatamente pelo zênite duas vezes ao ano (sombra nula).

4. **Declinação Magnética e Erro Sistemático:**

   *Se um grupo alinhar um Relógio de Sol no pátio usando apenas uma bússola sem corrigir a declinação magnética regional (*$\approx -20,8^\circ\text{ W}$*), o que acontecerá com a leitura das horas? Como o Método do Gnômon evita esse problema?*

   > *Expectativa de resposta:* O mostrador ficará girado em cerca de $21^\circ$, introduzindo um erro sistemático superior a $1\text{h}20\text{min}$ na leitura das horas (considerando $15^\circ/\text{h}$). O Método do Gnômon resolve o problema ao determinar diretamente o Norte Geográfico verdadeiro pela simetria do movimento solar.

## 4. Justificativa Didática

O ensino de Astronomia de Posição no Ensino Médio frequentemente fica restrito a esquemas estáticos em livros didáticos, o que favorece a memorização mecânica e a reprodução de erros conceituais importados do Hemisfério Norte (como a direção fixa da sombra ao meio-dia) ou a confusão entre Norte Geográfico e Norte Magnético.

Este recurso didático é adequado ao nível médio e ao conteúdo por quatro razões centrais:

1. **Acessibilidade matemática e rigor conceitual:** utiliza apenas geometria euclidiana básica (círculos concêntricos e bissetriz perpendicular) e trigonometria do triângulo retângulo, ferramentas já dominadas pelos estudantes do Ensino Médio, sem abrir mão da precisão astronômica.

2. **Aprendizagem ativa e investigativa:** coloca o estudante para coletar dados reais, lidar com incertezas experimentais e confrontar sua previsão inicial (bússola) com a evidência geométrica (sombra solar).

3. **Integração entre prototipagem aberta (FabLab) e baixo custo (ACEU):** ao projetar e disponibilizar o kit autoral de disco giratório impresso em 3D no FabLab da FCT/UNESP lado a lado com a montagem em papelão/MDF, o recurso evidencia o potencial da fabricação digital aberta na formação docente e garante replicabilidade imediata em escolas públicas.

4. **Superação de barreiras logísticas com o simulador:** aulas noturnas, tempo nublado ou grade horária curta costumam inviabilizar práticas solares. O simulador HTML/JS garante que o experimento possa ser conduzido em qualquer turno e ainda expande a investigação para outras latitudes e épocas do ano.

## 5. Referências

* BRASIL. Ministério da Educação. **Base Nacional Comum Curricular (BNCC)**: Ensino Médio. Brasília, DF: MEC, 2018.

* NOAA – National Centers for Environmental Information. **World Magnetic Model (WMM) / Magnetic Declination Calculator**. Boulder, CO: NOAA, 2025. Disponível em: https://www.ngdc.noaa.gov/geomag/calculators/magcalc.shtml.

* OBSERVATÓRIO NACIONAL (ON). **Anuário do Observatório Nacional**: Efemérides Astronômicas. Rio de Janeiro: MCTI/ON, 2026.

* OLIVEIRA FILHO, Kepler de Souza; SARAIVA, Maria de Fátima Oliveira. **Astronomia e Astrofísica**. 4. ed. São Paulo: Livraria da Física, 2017.

* PINTO, Fernando Carlos Rodrigues. **Roteiro e Relatório de Campo: Oficina Prática de Gnômon**. Presidente Prudente: FCT/UNESP, 2026. (Material didático da disciplina Astronomia Básica).