---
title: "Desvendando Tanenbaum: Cap. 2 – A Camada Física: Sinais, Meios e Infraestrutura de Transmissão"
date: 2026-12-08T01:00:00-03:00
draft: false
series: ["Desvendando Tanenbaum"]
tags:
  - redes-de-computadores
  - tanenbaum
  - camada-fisica
  - transmissao-de-dados
  - fibra-optica
  - modulacao-digital
  - multiplexacao
  - pstn
  - redes-celulares
  - satelites
summary: "Um guia técnico completo da Camada Física segundo Tanenbaum (6ª ed.): meios guiados e sem fio, Fourier, Nyquist, Shannon, modulação, multiplexação, PSTN, redes celulares 1G–5G, HFC/DOCSIS, satélites e regulação do espectro."
---

> **Aviso e Créditos Acadêmicos:** Este artigo é uma síntese didática aprofundada baseada no **Capítulo 2 ("A camada física")** de *Redes de Computadores* (6ª edição), de **Andrew S. Tanenbaum, Nick Feamster e David J. Wetherall** (pp. 57–124). O conteúdo organiza os temas do capítulo com explicações estruturadas, diagramas visuais e tabelas comparativas para estudo e revisão técnica, sem substituir a leitura integral da obra original.

## Mapa do Capítulo e Conexão na Pilha

Partindo do modelo híbrido de cinco camadas introduzido no Capítulo 1, iniciamos a jornada de baixo para cima pela **camada física** — o alicerce material e teórico das redes de computadores. Seu problema central é definir as interfaces elétricas, ópticas, eletromagnéticas e de sincronização necessárias para transmitir um fluxo bruto de bits de uma máquina para outra através de canais físicos reais.

Essa camada resolve o desafio de converter informação digital em sinais analógicos (tensões, pulsos de luz, ondas de rádio), transportá-los sob limites físicos intransponíveis (largura de banda, atenuação, distorção e ruído térmico), compartilhar o meio entre múltiplos fluxos por multiplexação e explicar como operam as grandes infraestruturas de acesso e longa distância (telefonia fixa, redes celulares, TV a cabo e satélites).

> **O que fica em aberto para o Capítulo 3 (Camada de Enlace):** A camada física entrega apenas um fluxo bruto de bits sem garantias de integridade — bits podem chegar invertidos por ruído ou interferência, e o total recebido pode divergir do enviado. Enquadramento, detecção e correção de erros em blocos, controle de fluxo e retransmissões entre nós adjacentes são responsabilidades da camada de enlace.

---

## 1. Meios de Transmissão Guiados

Nos meios guiados, o sinal permanece confinado ao longo de um caminho físico delimitado (fio metálico ou fibra de vidro). A escolha envolve compromissos entre largura de banda (medida em Hz, MHz ou GHz), atraso, custo e facilidade de manutenção. Dependendo do sentido do fluxo, um enlace pode operar em modo **simplex** (unidirecional), **half-duplex** (bidirecional alternado) ou **full-duplex** (bidirecional simultâneo).

### Armazenamento Persistente (Mídia Física)
Gravar dados em fitas magnéticas ou discos e transportá-los fisicamente até o destino continua sendo uma alternativa surpreendentemente competitiva em largura de banda bruta.

> **Exemplo da fonte:** Uma caixa de $60 \times 60 \times 60\text{ cm}$ com 1.000 fitas Ultrium (totalizando 800 TB / 6,4 petabits na conta apresentada pelos autores) entregue em 24 horas nos EUA resulta em largura de banda efetiva superior a **70 Gbps** — ou mais de **1.700 Gbps** se o destino estiver a uma hora de distância. O gargalo é o **atraso** (horas ou dias), o que torna a abordagem inviável para Web, jogos e videoconferência.

### Pares Trançados (UTP e Blindados)
Dois fios de cobre isolados (~1 mm) são enrolados helicoidalmente para cancelar interferências eletromagnéticas, já que fios paralelos atuariam como antena. O sinal é transportado pela **diferença de potencial (ddp)** entre os dois fios, aumentando a imunidade a ruído externo.
- Em Ethernet de **100 Mbps**, utilizam-se 2 dos 4 pares (um para cada direção).
- Em **1 Gbps**, os 4 pares operam simultaneamente nos dois sentidos, exigindo decomposição do sinal transmitido localmente.
- Até **Cat 5e / Cat 6** usa-se predominantemente **UTP** (*Unshielded Twisted Pair*); a **Cat 7** adiciona blindagem individual em cada par e blindagem global no cabo.

### Cabo Coaxial e Linhas de Energia Elétrica
- **Cabo coaxial:** Possui núcleo central de cobre, isolante, malha cilíndrica entrelaçada e capa plástica, atingindo até **6 GHz** com excelente imunidade a ruído. Existem dois padrões principais: **50 ohms** (transmissões digitais) e **75 ohms** (transmissões analógicas e TV a cabo, devido ao casamento histórico 4:1 com antenas dipolo de 300 ohms).
- **Linhas de energia elétrica:** Sobrepõem sinais de dados em MHz à corrente elétrica de 50–60 Hz da fiação doméstica, alcançando pelo menos **500 Mbps**. Como a fiação elétrica não é trançada e aparelhos ligados/desligados geram ruído transitório, os sinais precisam evitar faixas licenciadas (como radioamador).

### Fibra Óptica
Um sistema óptico é composto por fonte de luz (**LED** ou **laser semicondutor**), meio de transmissão (núcleo de sílica envolvido por revestimento de menor índice de refração e capa plástica) e detector (**fotodiodo**). A luz permanece confinada no núcleo por **reflexão total interna** sempre que incide na fronteira núcleo/revestimento acima do ângulo crítico.

![Fibra Óptica: Reflexão Total Interna e Modos de Propagação](/images/tanenbaum-cap-2/fibra-optica-reflexao.svg)

- **Fibra multimodo:** Núcleo com diâmetro superior a $50\ \mu\text{m}$; múltiplos raios ricocheteiam em ângulos distintos (modos), causando dispersão modal; alcance de até ~15 km.
- **Fibra monomodo (modo único):** Núcleo de $8\text{ a }10\ \mu\text{m}$ (poucos comprimentos de onda), atuando como guia de onda em linha reta; atinge **100 Gbps por 100 km sem amplificação**.
- **Três bandas infravermelhas de operação** (25.000 a 30.000 GHz cada): **0,85 µm** (maior atenuação, curtas distâncias, lasers de arseneto de gálio), **1,30 µm** e **1,55 µm** (perda inferior a 5% por km; a banda de 1,55 µm permite amplificadores ópticos dopados com érbio — EDFA). A atenuação é expressa em decibéis por quilômetro: para um fator de potência de 2, tem-se $10\log_{10} 2 = 3\text{ dB}$.
- **Conexões e sintonia:** Conectores mecânicos perdem 10% a 20% da luz; junções mecânicas em luva (~5 min) perdem cerca de 10%; uniões por fusão produzem emendas quase invisíveis. A sintonia de comprimento de onda emprega interferômetros de **Fabry-Perot** ou **Mach-Zehnder**.
- **Gargalo eletrônico e trade-offs:** O tempo de resposta do fotodiodo limita um único canal a cerca de 100 Gbps, exigindo múltiplos canais paralelos. Em campo, fibras terrestres a 1 m de profundidade sofrem danos por retroescavadeiras e roedores; cabos submarinos enfrentam redes de pesca e até lulas gigantes. Além disso, a fibra é mais frágil a curvaturas, unidirecional por natureza e possui interfaces mais caras que o cobre.

| Critério | Par Trançado (UTP Cat 5e/6/7) | Cabo Coaxial (50 / 75 ohms) | Fibra Óptica (Monomodo / Multimodo) |
|---|---|---|---|
| **Princípio físico** | Diferença de potencial (ddp) em fios de cobre trançados | Condutor central de cobre + malha cilíndrica isolante | Pulsos de luz confinados por reflexão total interna |
| **Largura de banda típica** | Dezenas a centenas de MHz | Até 6 GHz | 25.000 a 30.000 GHz por banda infravermelha (0,85 / 1,30 / 1,55 µm) |
| **Espaçamento de repetidores** | Alguns quilômetros (~100 m em LANs) | Maior que par trançado | ~50 km em linhas longas (até 100 km a 100 Gbps em monomodo) |
| **Imunidade a ruído / EMI** | Moderada (melhora com blindagem na Cat 7) | Excelente imunidade ao ruído | Total (imune a picos de tensão, EMI e corrosão química) |
| **Aplicação principal** | Circuitos terminais (Cat 3), LANs Ethernet | Redes HFC de TV a cabo / DOCSIS (75 ohms) | *Backbones* de longa distância, FTTH/PON, LANs de alta velocidade |

---

## 2. Transmissão Sem Fio e Propagação pelo Espectro

Além de viabilizar a mobilidade, a transmissão sem fio supera obstáculos geográficos (montanhas, florestas, pântanos) onde cabos são inviáveis. A comunicação digital moderna sem fio remonta ao projeto **ALOHA** (década de 1970, Norman Abramson, Universidade do Havaí).

### O Espectro Eletromagnético
Elétrons em movimento irradiam ondas eletromagnéticas que se propagam no vácuo à velocidade da luz ($c \approx 3 \times 10^8\text{ m/s}$, ou ~30 cm/ns; no cobre ou na fibra, cerca de $2/3$ desse valor). Frequência ($f$) e comprimento de onda ($\lambda$) obedecem à relação fundamental:

$$
\lambda f = c
$$

Como regra prática, com $\lambda$ em metros e $f$ em MHz, temos $\lambda f \approx 300$ (por exemplo, $100\text{ MHz} \Rightarrow \lambda \approx 3\text{ m}$; $1.000\text{ MHz} \Rightarrow \lambda \approx 0{,}3\text{ m}$). A ITU classifica o espectro em bandas de **LF** (*Low Frequency*) até **THF** (*Tremendously High Frequency*). Rádio, micro-ondas, infravermelho e luz visível são moduláveis para comunicação; já ultravioleta, raios X e raios gama são difíceis de modular, não atravessam prédios e são perigosos aos seres vivos.

![Espectro Eletromagnético e Modos de Propagação Sem Fio](/images/tanenbaum-cap-2/espectro-propagacao.svg)

### Espalhamento Espectral e UWB
Enquanto transmissões de banda estreita ($\Delta f / f \ll 1$) priorizam eficiência espectral, técnicas de espectro espalhado sacrificam largura de banda para ganhar resistência a interferências e desvanecimento por múltiplos caminhos:
- **FHSS (*Frequency Hopping Spread Spectrum*):** O transmissor salta entre frequências centenas de vezes por segundo seguindo uma sequência pseudoaleatória; ideal para bandas ISM congestionadas e resistência à obstrução.
- **DSSS (*Direct Sequence Spread Spectrum*):** Multiplica o sinal de dados por uma sequência de código, espalhando-o por uma banda larga e permitindo compartilhamento simultâneo (base do CDMA, 3G, GPS e antigo 802.11b).
- **UWB (*Ultra-WideBand*):** Utiliza pulsos curtos de baixíssima densidade de potência ocupando pelo menos **500 MHz** (ou 20% da frequência central). Entrega centenas de Mbps em curtas distâncias coexistindo abaixo do piso de ruído, além de permitir localização de alta precisão.

### Comportamento Físico por Faixa do Espectro
- **Rádio (VLF, LF, MF, HF, VHF):** Ondas omnidirecionais que penetram prédios. Enquanto nos meios guiados a atenuação cai por fração fixa por distância (ex.: 20 dB por 100 m no par trançado), no espaço livre cai cerca de **6 dB cada vez que a distância dobra**. Em VLF/LF/MF propagam-se como **ondas terrestres** (até ~1.000 km; rádio AM usa MF). Em HF e VHF, atingem a **ionosfera** (100–500 km de altura) e são refratadas de volta à Terra, permitindo alcance intercontinental.
- **Micro-ondas (> 100 MHz):** Propagam-se em linha reta e podem ser focalizadas por antenas parabólicas. Como a curvatura da Terra exige visada direta, torres de 100 m precisam de repetidores a cada ~80 km. Sofrem **enfraquecimento por múltiplos caminhos** (*multipath fading*) e, acima de **4 GHz**, absorção pela chuva (operadoras costumam manter 10% dos canais como reserva).
- **Infravermelho:** Curto alcance, barato e direcional (controles remotos), porém bloqueado por objetos sólidos.
- **Luz no espaço livre (Laser):** Enlaces ponto a ponto entre telhados com altíssima largura de banda, baixo custo e sem necessidade de licença (FCC).

> **Exemplo da fonte:** Em uma conferência na Europa, um enlace a laser entre dois prédios funcionou perfeitamente à noite, mas falhou pontualmente às 9h da manhã nos três dias seguintes: o calor do sol gerou correntes de convecção térmica sobre o telhado, desviando o feixe laser do fotodetector.

---

## 3. De Formas de Onda a Bits: Teoria, Modulação e Multiplexação

### Análise de Fourier e Limites de Nyquist e Shannon
Qualquer sinal periódico $g(t)$ de período $T$ e frequência fundamental $f = 1/T$ pode ser decomposto por uma **Série de Fourier** em soma de senos e cossenos de frequências harmônicas:

$$
g(t) = \frac{1}{2}c + \sum_{n=1}^{\infty} a_n \sin(2\pi n f t) + \sum_{n=1}^{\infty} b_n \cos(2\pi n f t)
$$

Canais físicos atuam como filtros passa-baixas com frequência de corte $f_c$ (ponto de $-3\text{ dB}$, onde a potência cai pela metade). Harmônicos acima de $f_c$ são atenuados, arredondando pulsos quadrados. No exemplo clássico do livro, ao enviar o caractere ASCII `"b"` (`01100010`) por uma linha telefônica de ~3 kHz a 9.600 bps (primeiro harmônico em 1.200 Hz), apenas 2 harmônicos atravessam o canal; a 38.400 bps, nenhum harmônico passa.

Dois teoremas estabelecem os limites matemáticos da transmissão:

1. **Teorema de Nyquist (canal sem ruído):** Para largura de banda $B$ (Hz) e $V$ níveis discretos de sinal (exigindo $2B$ amostras/s):
   $$
   \text{Taxa máxima} = 2B \log_2 V \text{ bits/s}
   $$
   *(Um canal sem ruído de 3 kHz com sinal binário $V=2$ limita-se a 6.000 bps.)*

2. **Capacidade de Shannon (canal com ruído térmico):** Relaciona $B$ à relação sinal-ruído $S/N$ (em decibéis, $\text{SNR}_{\text{dB}} = 10\log_{10}(S/N)$):
   $$
   C = B \log_2\left(1 + \frac{S}{N}\right) \text{ bits/s}
   $$
   *(Exemplo da fonte: uma linha ADSL com $B \approx 1\text{ MHz}$ e $\text{SNR} = 40\text{ dB}$, isto é, $S/N = 10.000$, tem teto teórico pouco acima de 13 Mbps — na prática especificada em até 12 Mbps.)*

### Modulação Digital: Banda Base e Banda Passante
A modulação converte bits em fenômenos físicos mensuráveis. Na **banda base** (frequências próximas de zero), utilizam-se códigos de linha; na **banda passante**, os dados modulam amplitude (**ASK**), frequência (**FSK**), fase (**BPSK / QPSK**) ou amplitude e fase simultaneamente (**QAM**).

![Modulação Digital: Códigos de Linha e Diagramas de Constelação](/images/tanenbaum-cap-2/codigos-linha-constelacao.svg)

- **NRZ (*Non-Return-to-Zero*):** Tensão positiva = 1, negativa = 0; simples, mas sequências longas de bits iguais causam perda de *clock* e desequilíbrio de componente CC.
- **NRZI (*NRZ Inverted*):** Uma transição representa 1; ausência de transição representa 0 (usado em USB).
- **Manchester:** Faz XOR do *clock* com os dados; garante sincronização em todo bit, mas exige o dobro de largura de banda (100% de *overhead*; Ethernet clássica).
- **Bipolar / AMI (*Alternate Mark Inversion*):** `0` = 0 V; `1` alterna entre $+V$ e $-V$ para manter equilíbrio CC.
- **4B/5B, 8B/10B e Embaralhamento (*Scrambling*):** Mapeiam blocos para garantir transições com baixo *overhead* (20% no 4B/5B) ou aplicam XOR com sequência pseudoaleatória (sem *overhead* de banda) para espalhar energia espectral.
- **Constelações QPSK e QAM:** No QPSK (4 fases), cada símbolo leva 2 bits; no QAM-16 são 4 bits/símbolo e no QAM-64 são 6 bits/símbolo. O **Código Gray** atribui bits de modo que pontos vizinhos na constelação difiram por apenas 1 bit, minimizando erros quando há ruído.

### Multiplexação: FDM, OFDM, TDM, CDMA e WDM
Para compartilhar um mesmo meio físico entre múltiplos fluxos sem interferência destrutiva, a camada física emprega cinco abordagens principais:

![Multiplexação: FDM, OFDM, TDM e WDM](/images/tanenbaum-cap-2/multiplexacao-fdm-ofdm-tdm-wdm.svg)

- **FDM:** Divide o espectro em subfaixas separadas por **bandas de proteção** (*guard bands*).
- **OFDM:** Usa dezenas ou centenas de subportadoras matematicamente ortogonais (o pico de uma coincide com o zero das vizinhas), dispensando bandas de proteção; base do Wi-Fi 802.11, 4G, DOCSIS 3.1 e ADSL (sob o nome DMT).
- **TDM vs. STDM:** No TDM, usuários revezam-se em *slots* fixos síncronos (T1/E1, SONET, GSM); no **STDM** (*Statistical TDM*), a alocação ocorre sob demanda (base da comutação de pacotes).
- **WDM / DWDM:** Versão óptica da FDM na fibra. O DWDM comprime o espaçamento para até 12,5 GHz, suportando até **320 canais por fibra** com amplificadores ópticos a cada 1.000 km.
- **CDMA:** Cada estação recebe uma **sequência de chips** bipolar ($\pm 1$) de tamanho $m$ ortogonal às demais (como os códigos de Walsh):
  $$
  S \cdot T \equiv \frac{1}{m} \sum_{i=1}^{m} S_i T_i = 0, \qquad S \cdot S = 1, \qquad S \cdot \overline{S} = -1
  $$
  Os sinais somam-se linearmente no canal; o receptor recupera o bit de uma estação calculando o produto interno normalizado entre o sinal composto e a sequência dessa estação.

---

## 4. A Rede Pública de Telefonia Comutada — PSTN

Estender cabos privados por vias públicas é caro e geralmente ilegal, razão pela qual redes de longa distância historicamente apoiaram-se na **PSTN** (*Public Switched Telephone Network*), concebida originalmente para voz analógica (~3.100 Hz). O comprimento somado de todos os circuitos terminais do planeta equivale a cerca de mil viagens de ida e volta da Terra à Lua.

### O Circuito Terminal: Modems, ADSL e Fibra Óptica (PON)
- **Modems telefônicos:** Limitados a 3.100 Hz; alcançam **56 kbps** (contra 33,6 kbps entre dois modems analógicos) porque a ponta do ISP conecta-se digitalmente à estação final, eliminando o ruído de quantização de um dos trechos (8.000 amostras/s $\times$ 7 bits úteis + 1 de controle nos EUA = 56.000 bps).
- **xDSL / ADSL:** Divide 1,1 MHz do par trançado em **256 subcanais de 4.312,5 Hz** via DMT/OFDM. Um divisor analógico junto ao **NID** (*Network Interface Device*) separa voz (**POTS**, 0–4 kHz) dos dados (> 26 kHz) encaminhados ao **DSLAM** na central. Evoluiu de ADSL/ADSL2+ (até 24 Mbps) para VDSL2 (até 200/100 Mbps) e **G.fast** com *bonding* e FTTdp (~1 Gbps a 100 m).
- **FTTX / PON (*Passive Optical Network*):** Variações FTTN, FTTdp, FTTC e **FTTH**. Até ~100 residências compartilham uma fibra até a central por meio de divisores ópticos passivos (sem energia na rua). No padrão **GPON**, o *downstream* é difundido com criptografia (2,4 Gbps) e o *upstream* (1,2 ou 2,4 Gbps até 20 km) é coordenado em fatias de tempo sincronizadas.

### Troncos Digitais (PCM, T1/E1, SONET) e Comutação
Na estação final, um **codec** digitaliza a voz por **PCM** (*Pulse Code Modulation*): 8.000 amostras/s (a cada $125\ \mu\text{s}$) quantizadas em 8 bits com escala logarítmica (*companding* $\mu$-law ou A-law, padrão ITU G.711), gerando **64 kbps**.
- **T1 e E1:** O tronco **T1** multiplexa 24 canais de 8 bits + 1 bit de enquadramento = 193 bits a cada $125\ \mu\text{s}$ (**1,544 Mbps**). O padrão europeu **E1** agrupa 32 canais (30 dados + 2 sinalização) = **2,048 Mbps**.
- **SONET / SDH:** Transmite quadros síncronos de **810 bytes** (9 linhas $\times$ 90 colunas: 3 colunas de *overhead* de seção/linha + 87 colunas do *Synchronous Payload Envelope* — SPE) a cada $125\ \mu\text{s}$, definindo a taxa base **STS-1 / OC-1 = 51,84 Mbps** brutos (49,536 Mbps úteis), escalando até **OC-768 / STM-256 = 39.813,12 Mbps**.

![PSTN: Arquitetura ADSL e Comutação de Circuitos vs. Pacotes](/images/tanenbaum-cap-2/pstn-adsl-comutacao.svg)

| Critério | Comutação de Circuitos | Comutação de Pacotes |
|---|---|---|
| **Configuração de chamadas** | Obrigatória (estabelecimento prévio) | Não necessária |
| **Caminho físico dedicado** | Sim | Não |
| **Cada pacote segue a mesma rota** | Sim | Não |
| **Os pacotes chegam em ordem** | Sim | Não |
| **A falha de um switch é fatal** | Sim | Não |
| **Largura de banda disponível** | Fixa | Dinâmica |
| **Momento de possível congestionamento** | Durante a configuração | Em todos os pacotes |
| **Largura de banda potencialmente desperdiçada** | Sim | Não |
| **Transmissão *store-and-forward*** | Não | Sim |
| **Tarifação tradicional** | Por minuto | Por byte |

---

## 5. Redes Celulares, Redes por Cabo e Satélites

![Redes Celulares, Espectro HFC/DOCSIS e Órbitas de Satélites](/images/tanenbaum-cap-2/celulas-hfc-satelites.svg)

### Redes de Telefonia Móvel (1G a 5G)
Para contornar a escassez do espectro licenciado, redes móveis dividem o território em **células** (modeladas como hexágonos) com **reutilização de frequências** em células não adjacentes e subdivisão em **microcélulas** em áreas densas. Durante o deslocamento, ocorre o **handoff** (*hard handoff* desconecta antes de reconectar; *soft handoff* conecta à nova estação antes de soltar a antiga), enquanto o **paging** localiza o aparelho para entregas de chamada.

- **1G (Voz analógica):** AMPS (1983, EUA), células de 10–20 km e canais de 30 kHz.
- **2G (Voz digital — GSM):** Introduziu compactação, criptografia e SMS. Controlado por **BSC**, **MSC**, **HLR** e **VLR**, o GSM combina FDM e TDM: na faixa de 900 MHz usa 124 pares de canais simplex de 200 kHz, cada qual dividido em 8 *slots* TDM (1 quadro TDM = 4,615 ms; 26 quadros = multiquadro de 120 ms), entregando 13 kbps líquidos para voz.
- **3G (Voz e dados digitais — WCDMA):** Baseada em CDMA de banda larga (3,84 Mchips/s em canais de 5 MHz). No *uplink* assíncrono, emprega sequências pseudoaleatórias e **controle rápido de potência (1.500 vezes/s)** para neutralizar o problema "perto-longe", além de facilitar *soft handoff*.
- **4G LTE (Comutação de pacotes):** Elimina a comutação de circuitos, operando sobre o núcleo IP **EPC** (*Evolved Packet Core*: S-GW, MME, P-GW, HSS) com estações **eNodeB** e voz via **VoLTE**.
- **5G:** Combina células menores, **ondas milimétricas (mmWave, 20–300 GHz)** com antenas altamente direcionais, **Massive MIMO / FD-MIMO** e **fatiamento de rede (*network slicing*)** sobre SDN e NFV, mirando taxas de até 20 Gbps e latência ultrabaixa.

### Redes por Cabo: HFC e DOCSIS
Antigas redes unidirecionais de TV por antena comunitária evoluíram para arquiteturas **HFC (*Hybrid Fiber Coax*)**: fibra óptica até nós de bairro e cabo coaxial compartilhado até as residências, gerenciados pelo **CMTS** (*Cable Modem Termination System*) no *headend*.
- **Alocação espectral (EUA):** 5–42 MHz (*upstream*), 54–550 MHz (canais de TV de 6 MHz e rádio FM) e 550–750+ MHz (*downstream*).
- **DOCSIS:** Evoluiu até o **DOCSIS 3.1** (OFDM, > 1 Gbps *downstream*) e Full Duplex simétrico. Um canal de 6 MHz entrega ~27 Mbps úteis em QAM-64 e ~39 Mbps úteis em QAM-256.
- **Meio compartilhado:** Diferentemente do par dedicado da PSTN, vizinhos no mesmo nó de fibra compartilham o coaxial (operadoras fazem divisões de nó para reduzir de ~500 para ~70 casas). No *downstream* não há disputa (pacotes de 204 bytes); no *upstream*, mais ruidoso, o tempo é fatiado em **minislots** TDM disputados via CDMA ou ALOHA com *backoff* exponencial. Como todos recebem os pacotes no cabo, a criptografia bidirecional é obrigatória.

### Satélites de Comunicações (GEO, MEO e LEO)
Atuam como repetidores orbitais equipados com **transponders** (em modo *bent pipe* ou regeneração digital) para regiões remotas, cobertura móvel e radiodifusão (*broadcast*). Pequenas estações **VSAT** (antenas $\le 1\text{ m}$, ~1 W) costumam comunicar-se entre si passando por um *hub* terrestre de alto ganho.

| Critério | GEO (Geoestacionário) | MEO (Órbita Média) | LEO (Órbita Baixa) |
|---|---|---|---|
| **Altitude aproximada** | ~35.800 km (Equador) | ~5.000 a 15.000 km (GPS: 20.200 km) | Abaixo de 2.000 km |
| **Latência ida e volta** | ~270 ms (540 ms via VSAT com *hub*) | 35–85 ms | 40–150 ms (~50 ms típicos) |
| **Satélites p/ cobertura global** | 3 (exceto polos) | ~10 (~30 no GPS) | Dezenas a centenas (66 Iridium, 48 Globalstar) |
| **Rastreamento** | Antena fixa (imóvel no céu) | Rastreamento lento (~6 h de período) | Movimento rápido; *handoffs* orbitais frequentes |
| **Uso típico** | TV por satélite, VSATs rurais | Navegação (GPS) | Voz móvel e *backbone* de Internet (OneWeb, Iridium) |

---

## 6. Comparação de Redes de Acesso e Política na Camada Física

Escolhas de camada física não são puramente técnicas — elas respondem à confiabilidade em campo, economia de implantação e regulação governamental:
- **Confiabilidade comparada:** Medições do projeto MBA (FCC) mostram que cabo e DSL já atingem ao menos "dois noves" (99% de disponibilidade), aproximando-se dos históricos "cinco noves" da telefonia fixa; satélite e redes sem fio metropolitanas apresentam menor disponibilidade.
- **Alocação do espectro:** Coordenada globalmente pela **ITU-R**, mas decidida por agências nacionais (como a FCC nos EUA), que realizam leilões bilionários (bandas 5G em 24–49 GHz e Banda C 3,7–4,2 GHz) e mantêm faixas não licenciadas como **ISM** (902–928 MHz, 2,4 GHz), **U-NII** (5 GHz), **60 GHz** (absorção pelo oxigênio limitando o alcance) e *white spaces* (~700 MHz). Tecnologias como **LTE-U** exigem regras de convivência justa com o Wi-Fi.
- **Política celular e telefônica:** A padronização única do 1G nos EUA garantiu *roaming* nacional imediato, enquanto a fragmentação europeia só foi superada com o GSM no 2G. Nos EUA, o desmembramento da AT&T em 1984 criou **LATAs**, **LECs** e **IXCs**, posteriormente abertos à concorrência cruzada pelo *Telecommunications Act* de 1996, além do surgimento de operadoras virtuais (**MVNOs**). Hoje, debates regulatórios incluem vulnerabilidades no protocolo **SS7** e a distinção legal entre voz e SMS.

---

## 7. Glossário Técnico da Camada Física

| # | Termo Técnico | Definição Técnica Fiel à Fonte | Exemplo ou Aplicação no Livro |
|---|---|---|---|
| 1 | **Largura de banda** | Faixa de frequências transmitidas sem forte atenuação (Hz), ou taxa máxima de dados (bits/s). | Linha telefônica limitada a 3.100 Hz; canal ADSL com ~1 MHz. |
| 2 | **SNR (*Signal-to-Noise Ratio*)** | Razão entre potência do sinal ($S$) e ruído térmico ($N$), expressa em dB ($10\log_{10} S/N$). | Linha ADSL curta com SNR de 40 dB ($S/N = 10.000$). |
| 3 | **Taxa Baud** | Número de variações do sinal físico ou símbolos transmitidos por segundo em um canal. | Modem a 2.400 bauds carregando múltiplos bits por símbolo. |
| 4 | **QAM** | Modulação em banda passante que varia simultaneamente amplitude e fase em uma constelação. | QAM-16, QAM-64 e QAM-256 em redes DOCSIS e ADSL. |
| 5 | **OFDM** | Multiplexação que divide a banda em subportadoras estreitas e ortogonais sem bandas de proteção. | Wi-Fi 802.11, 4G LTE, DOCSIS 3.1 e ADSL (DMT). |
| 6 | **CDMA** | Espectro espalhado onde múltiplas estações compartilham a banda com sequências de chips ortogonais. | Redes celulares 3G (WCDMA) e sistema GPS. |
| 7 | **PCM** | Digitalização de voz a 8.000 amostras/s ($125\ \mu\text{s}$) com quantização logarítmica de 8 bits (64 kbps). | *Codecs* das estações finais da PSTN (ITU G.711). |
| 8 | **SONET** | Padrão TDM síncrono óptico com quadros de 810 bytes a cada $125\ \mu\text{s}$ (OC-1 = 51,84 Mbps). | Troncos de fibra óptica de longa distância de operadoras. |
| 9 | **HFC** | Arquitetura a cabo combinando troncos de fibra até nós de bairro e coaxial até as residências. | Acesso banda larga via padrão DOCSIS. |
| 10 | **Handoff (Handover)** | Transferência de uma conexão móvel ativa entre estações-base durante o deslocamento do usuário. | *Soft handoff* em redes CDMA 3G e *hard handoff* em FDM. |

---

> **Síntese de Fechamento:** A camada física estabelece que toda comunicação digital depende da conversão de bits em sinais analógicos sobre meios guiados ou não guiados, sob limites matemáticos intransponíveis impostos por Fourier, Nyquist e Shannon. Códigos de linha, modulação multinível (QAM), multiplexação (FDM, OFDM, TDM, CDMA, WDM) e grandes redes de acesso (PSTN/ADSL/PON, 1G–5G, HFC/DOCSIS e satélites) otimizam esse canal físico dentro de restrições econômicas e regulatórias. Como a camada física não garante integridade, delimitação de quadros nem controle de fluxo, esses problemas motivam diretamente o estudo da **Camada de Enlace de Dados** no Capítulo 3.
