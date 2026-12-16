# HVACLY NODE-MAINT — arquitetura de aquisição e interposer

Status: arquitetura preliminar; esquemático elétrico e pinagem da evaporadora deliberadamente NÃO LIBERADOS.
Alvo de pesquisa: Midea 42AFVCI18S5, após identificar a revisão da PCB.
Objetivo: observar sensores/sinais de manutenção sem substituir, interromper ou alterar o controle nativo.

## 1. Separação de produtos

NODE-MAINT não é extensão do emissor IR. É módulo de aquisição independente.

Dois modos devem ser distinguidos:

1. Probe auxiliar: termistor HVACLY próprio, instalado no ponto definido pelo procedimento técnico. Mede temperatura adicional; não é leitura do NTC original.
2. NTC-TAP: observação elétrica em paralelo ao sensor original. Só pode ser projetada quando topologia, tensão, faixa, impedância, curva e referência elétrica forem conhecidas. Não pode carregar ou alterar mensuravelmente o circuito original.

A fotografia ilustra chicotes de 2 e 4 vias e um termistor instalado na unidade interna. Não identifica fabricante, pinagem, função dos pinos ou compatibilidade com Midea. Não serve como esquemático de referência para fabricação.

## 2. Arquitetura em blocos

    EVAPORADORA / PCB — revisão identificada
    ┌─────────────────────────────────────────┐
    │ NTC original / circuito de leitura      │
    └──────────────────┬──────────────────────┘
                       │
          somente após caracterização elétrica
                       │
               J1 interposer específico
                       │
          proteção + limitação + desconexão
                       │
           front-end de alta impedância
                       │
             ADC externo / aquisição isolada
                       │
             MCU NODE-MAINT (ESP32 ou similar)
                       │
                 Wi-Fi / MQTT TLS
                       │
                   HVACLY Core

A fronteira entre PCB e NODE-MAINT deve ter isolamento galvânico quando a análise de risco e a topologia exigirem. Não presumir que GND da PCB seja SELV, comum ao GND do XIAO ou isolado da rede. O protótipo inicial não se conecta à PCB: começa como instrumento de caracterização separado.

## 3. Proibição de pinagem presumida

Não atribuir nomes como 5V, GND, NTC+, NTC−, SDA ou DATA aos pinos de 2/4 vias até medir e documentar. Número de vias, cor do fio ou posição física não são evidência.

Antes do circuito de interface, registrar:
- fabricante/modelo da evaporadora;
- part number e revisão da PCB;
- referência serigrafada do conector;
- vista de acoplamento e orientação da trava;
- part number do chicote original;
- continuidade dos fios com equipamento desenergizado;
- medições elétricas por instrumento adequado e procedimento seguro;
- estado ligado/desligado e condições ambientais;
- identificação do sensor e documentação de curva/resistência;
- se o sensor é NTC passivo, termistor digital ou outra interface.

Medições energizadas na PCB somente por técnico habilitado, com procedimento e instrumentos adequados à categoria/tensão. Não fazer sondagem exploratória com jumper ou fios soltos.

## 4. Requisitos do front-end

Quando a topologia estiver conhecida, selecionar AFE com base em:
- faixa de modo comum e diferencial;
- impedância de entrada e corrente de fuga;
- resolução, ruído, linearidade e taxa de amostragem;
- tensão máxima de falha e transientes;
- proteção ESD/surge compatível com o conector;
- isolamento galvânico e fonte isolada quando necessários;
- comportamento em circuito aberto, curto, desconexão e falha do NODE;
- impacto máximo permitido sobre a medição nativa.

Não selecionar divisor resistivo, pull-up, referência de 3,3 V ou ADC interno do ESP32 antes de conhecer o circuito original. Um divisor em paralelo pode deslocar a leitura que a evaporadora utiliza para controle e proteção.

## 5. Arquitetura elétrica em duas etapas

### Etapa A — caracterização sem conexão permanente

- Instrumento de bancada de alta impedância e categoria apropriada.
- Medir sensor isolado da placa apenas se procedimento do fabricante permitir e com unidade desenergizada.
- Obter tabela R/T ou medir pontos térmicos controlados com referência calibrada.
- Identificar se o controlador mede resistência, tensão de divisor, corrente ou protocolo digital.
- Documentar impedância equivalente e tolerância máxima de carga admissível.

### Etapa B — interposer por PCB

Somente após etapa A:
- conector chaveado específico da PCB/revisão;
- passagem nativa preservada por padrão;
- taps de medição protegidos;
- alta impedância calculada;
- isolamento galvânico quando exigido;
- sem injetar tensão na evaporadora;
- ramificação de monitoramento em falha não pode interromper o NTC original;
- remover NODE-MAINT não pode mudar funcionamento nativo.

Fail-open descreve a falha da ramificação de monitoramento, não abrir o circuito original do NTC. O caminho original deve continuar contínuo e inalterado.

## 6. Interfaces e conectores

Não congelar MPN, passo ou pinout antes de identificar conector original. A interface deve ter:
- chave mecânica e retenção;
- pinagem incompatível fisicamente entre famílias quando necessário;
- etiqueta com modelo e revisão da PCB;
- harness identificado nas duas pontas;
- proteção contra inversão e curto;
- pontos de teste;
- número de série e revisão de montagem.

Adaptadores de 2 e 4 vias são variantes mecânicas, não uma família universal. Criar matriz de compatibilidade por PCB e revisão.

## 7. Contrato de telemetria

Campos mínimos: assetId, nodeId, channelId, quantity, value, unit, measuredAt, receivedAt, source, acquisitionMethod, quality, calibrationId, boardManufacturer, boardModel, boardRevision, sensorReference, sensorCurve, evidenceRef e hardwareRevision.

Qualidade:
- MEASURED: canal e método validados;
- INFERRED: calculado/estimado, sem leitura direta;
- UNKNOWN: qualidade não determinada;
- UNVERIFIED: interface ainda não aprovada.

Não publicar coil_temperature como medida se canal estiver apenas inferido. Preservar leitura bruta, unidade, calibração e transformação.

## 8. Plano de validação / VUC gates

| Gate | Ensaio | Evidência exigida |
|---|---|---|
| M0 | Identificação PCB | Foto legível, P/N, revisão, conector |
| M1 | Identificação sensor | Datasheet/curva ou caracterização rastreável |
| M2 | Caracterização elétrica | Faixa, topologia, referência, impedância |
| M3 | Projeto AFE | Cálculos, esquemático, análise de falha |
| M4 | Não interferência | Comparação nativa com/sem tap, incerteza |
| M5 | Falha aberta/curto/desconexão | Controle original permanece seguro |
| M6 | Calibração térmica | Pontos de temperatura e instrumento rastreável |
| M7 | Piloto de campo | Logs, fotos, duração, falhas e aprovação |

Até M4, compatibilidade é UNVERIFIED. Qualquer alteração perceptível no controle nativo reprova o tap.

## 9. Primeiro perfil: Midea 42AFVCI18S5

Identidade informada:
- evaporadora Midea 42AFVCI18S5;
- condensadora 38TVCI18S5;
- módulo Wi-Fi reportado EU-SK105.

Faltam P/N e revisão da PCB, fotos nítidas dos conectores e documentação elétrica que associe T1/T2 aos pontos reais. Não assumir que módulo Wi-Fi expõe temperatura de serpentina nem que conector ilustrado de 4 vias seja o da Midea.

## 10. Artefatos após M0–M2

- hardware/node-maint/<manufacturer>/<board-revision>/schematic.kicad_sch
- pcb.kicad_pcb
- harness-drawing.pdf
- pinout.yaml
- sensor-curve.csv
- afe-calculations.md
- failure-analysis.md
- bench-evidence/

Criar esses arquivos somente com pinagem e parâmetros elétricos comprovados. Não criar símbolo/conector fictício e apresentá-lo como esquemático de produção.

## 11. Decisão de engenharia

NODE-MAINT começa como projeto de medição e caracterização. O primeiro hardware que pode avançar sem depender da PCB do split é um probe NTC auxiliar independente, identificado explicitamente como sensor adicional. O NTC-TAP original permanece bloqueado até comprovar interface elétrica e não interferência.
