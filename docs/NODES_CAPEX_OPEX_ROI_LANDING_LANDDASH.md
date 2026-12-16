# HVACLY — nós físicos, integração, custos e lançamento

**Status:** arquitetura de referência para protótipo; valores econômicos são estimativas de planejamento, não cotações fechadas.  
**Relacionado:** [Split Control Dashboard IR/Wi-Fi](./SPLIT_CONTROL_DASHBOARD_IR_WIFI.md)

## 1. Evidência das fotos

### Foto A — nó compacto
A placa está identificada visualmente como **Seeed Studio XIAO ESP32-C3**, instalada em invólucro impresso em 3D. A peça frontal tem quatro ressaltos; a imagem não permite confirmar se são botões funcionais ou elementos mecânicos. Também não comprova que o circuito contenha estágio de potência para LED IR, receptor IR, condicionamento analógico ou proteção de entradas.

Referências oficiais:
- Produto: https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html
- Wiki e pinout: https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/
- Datasheet da família: https://files.seeedstudio.com/wiki/XIAO/Seeed-Studio-XIAO-Series-SOM-Datasheet.pdf

O XIAO ESP32-C3 oferece ESP32-C3 RISC-V até 160 MHz, Wi-Fi 2,4 GHz, BLE 5, 4 MB flash, 400 KB SRAM, GPIO e ADC. Dimensões nominais da placa: 21 × 17,8 mm. O ADC do MCU não deve ser ligado diretamente a sinais desconhecidos da evaporadora.

### Foto B — adaptadores e chicotes
O desenho mostra:
- adaptador de 2 pinos com cabo de extensão;
- adaptador de 4 pinos, extensão e um termistor instalado na unidade interna, descrito como diferente do sensor de ar de retorno.

A figura não identifica fabricante, número de peça, modelo de evaporadora, pinagem, tensão, curva NTC ou função de cada pino. **2 pinos e 4 pinos são formatos ilustrados, não padrões universais.** Não replicar a ligação na Midea 42AFVCI18S5 sem manual e medição da revisão exata da PCB.

## 2. Arquitetura atualizada dos nós

    SPLIT LEGADO (IR) ── IR ──> NODE-IR (XIAO ESP32-C3)
                                    ├── driver transistor/MOSFET ──> LED IR 940 nm
                                    ├── receptor IR 38 kHz (opcional)
                                    └── Wi-Fi/MQTT TLS ───────────────┐
                                                                      │
    SPLIT MODERNO (Wi-Fi/LAN/API) <── driver oficial/comunitário ─────┤
                                                                      v
    PCB EVAPORADORA ── chicote/interposer por modelo ──> NODE-MAINT  HVACLY CORE/API
                                                          ├── proteção + AFE     │
                                                          └── NTC validado       v
                                                                     Event Store + auditoria
                                                                              │
                                                                              v
                                                                  Dashboard / Landdash

### NODE-IR — legado
O XIAO é o controlador. O LED IR não deve ser alimentado diretamente por GPIO: usar transistor/MOSFET dimensionado, resistor limitador, desacoplamento e proteção de alimentação. Receptor IR opcional é componente distinto do emissor. IR unidirecional não confirma execução do comando.

### Integração Wi-Fi — moderno
Não requer obrigatoriamente nó físico HVACLY adicional. O driver pode comunicar-se diretamente com o split pela LAN ou API oficial/cloud. Um XIAO só entra quando houver necessidade demonstrada de bridge ou interface local. O EU-SK105 e a Midea 42AFVCI18S5/38TVCI18S5 continuam como perfil a validar, não compatibilidade certificada.

### NODE-MAINT — manutenção/sensores
Acessório separado do NODE-IR para leitura de sinais existentes ou termistor auxiliar validado. Deve conter chicote/interposer específico da PCB/revisão, proteção contra sobretensão/ESD/inversão, condicionamento analógico, filtro, identificação mecânica anti-erro e calibração por canal.

**Não assumir que o adaptador de 4 pinos da figura lê o NTC original.** A legenda descreve um termistor dentro da unidade, mas não fornece o esquema elétrico. Não conectar ADC do XIAO diretamente à PCB.

## 3. Contrato de dados do nó

Cada leitura publica: assetId, nodeId, channelId, quantity, value, unit, measuredAt, receivedAt, source, quality, calibrationId e evidenceRef. Exemplo: canal indoor_coil_ntc, grandeza temperature, unidade degC, origem ntc_interposer, qualidade measured. Estados de controle permanecem separados: desired, commanded, reported e inferred.

## 4. Componentes e URLs

| Item | Função | Referência |
|---|---|---|
| Seeed XIAO ESP32-C3 | MCU Wi-Fi/BLE do NODE-IR | https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html |
| Wiki/pinout XIAO | GPIO, alimentação e interfaces | https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/ |
| LED IR 940 nm | Emissor óptico | https://www.mouser.com/c/optoelectronics/led-indication/ir-leds/ |
| Receptor Vishay TSOP38238 | Recepção IR 38 kHz | https://www.vishay.com/en/product/82491/ |
| Transistor/MOSFET + resistores | Driver de corrente do LED | Selecionar após corrente e tensão definidas |
| Regulador DC/DC protegido | Alimentação | Selecionar após medir fonte disponível; não presumir 5 V |
| JST/conector travável | Chicote | Selecionar passo, chaveamento e corrente conforme PCB |
| PCB de interface | Proteção, driver e AFE | Projeto próprio por revisão |
| Caixa impressa 3D | Proteção mecânica | CAD próprio e material adequado à temperatura |

Não comprar adaptador apenas pela contagem de pinos. Exigir MPN, passo, chaveamento, pinagem e compatibilidade documentada.

## 5. CAPEX estimado por máquina

### 5.1 NODE-IR — um gateway por split

| Componente/atividade | Estimativa (R$) |
|---|---:|
| XIAO ESP32-C3 | 47 |
| LED IR 940 nm / conjunto emissor | 25 |
| Receptor IR 38 kHz | 14 |
| Regulador e proteção | 13 |
| Conectores e chicote | 20 |
| Transistor, resistores e passivos | 25 |
| PCB / montagem eletrônica | 25 |
| Caixa impressa 3D e fixação | 15 |
| **Subtotal BOM** | **184** |
| Montagem, gravação e teste | 50 |
| Comissionamento em campo | 40 |
| **CAPEX instalado estimado** | **274** |

Estimativas arredondadas de planejamento, não orçamento fechado. Não incluem frete, tributos, ferramentas, certificações, NRE nem margem comercial. Caixa e PCB exigem cotação após congelar desenho.

### 5.2 Split moderno Wi-Fi
Se o split já oferece Wi-Fi e driver/API compatível, CAPEX de hardware HVACLY por máquina pode ser zero. Prever R$ 30–80 por máquina para onboarding, credenciais, validação e cadastro, mais eventual gateway compartilhado. Não comprar XIAO por padrão.

### 5.3 NODE-MAINT / leitura NTC
Adicionar provisoriamente R$ 60–160 por unidade, conforme canais, isolamento, proteção, conectores e calibração. **Não liberar produção nem fechar BOM** até validar esquema elétrico, curva NTC, revisão da PCB e segurança em falha aberta/curto.

## 6. OPEX e ROI — cenário ilustrativo por máquina

Premissas hipotéticas para modelagem:
- mensalidade por split: R$ 49,90;
- infraestrutura, mensageria e armazenamento: R$ 4,90/mês;
- suporte/operação alocados: R$ 3,00/mês;
- reserva de reposição/garantia: R$ 2,00/mês;
- OPEX total: R$ 9,90/mês;
- CAPEX instalado NODE-IR: R$ 274.

| Indicador | Resultado |
|---|---:|
| Receita mensal | R$ 49,90 |
| OPEX mensal | R$ 9,90 |
| Margem de contribuição | R$ 40,00 |
| CAPEX instalado | R$ 274,00 |
| Payback simples | 6,85 meses |
| Contribuição em 12 meses, antes de impostos/CAC | R$ 206,00 |
| ROI simples em 12 meses sobre CAPEX | 75,9% |

Fórmulas:
- margem mensal = mensalidade − OPEX;
- payback = CAPEX instalado ÷ margem mensal;
- ROI 12m = ((margem mensal × 12) − CAPEX) ÷ CAPEX.

O cálculo não inclui impostos, taxas de pagamento, CAC, inadimplência, churn, custo de capital, desenvolvimento, certificação, estoque, deslocamento adicional ou comissão. Se a receita for visita avulsa, recalcular por visita/contrato. Para Wi-Fi nativo, recalcular com CAPEX menor e custo de integração.

## 7. Documentação obrigatória por revisão

1. BOM: fabricante, MPN, fornecedor, preço/data e substitutos aprovados.
2. Esquema elétrico + fontes CAD da PCB, versão e revisão.
3. PINOUT: vista de referência, pinagem confirmada e método de medição.
4. Matriz de compatibilidade: marca, modelo, PCB P/N, revisão, firmware e PASS/FAIL/UNVERIFIED.
5. Calibração NTC: tabela R/T, tolerância, curva beta ou Steinhart-Hart, instrumento e calibração.
6. Testes de segurança: isolamento quando aplicável, ESD, inversão, curto/aberto, temperatura e EMC.
7. Firmware: versão, build, assinatura, OTA, rollback e configuração.
8. Instalação: procedimento técnico, fotos, fixação, roteamento e checklist.
9. Evidências de campo: medições, timestamps, fotos, hash e responsável.
10. Changelog por revisão de hardware/firmware/driver.

Toda compatibilidade deve ser PASS, FAIL ou UNVERIFIED com evidência. Contagem de pinos não é evidência.

## 8. Landing page e HVACLY Landdash

### Landing page pública
- Mensagem: “Monitore e controle sua frota de splits em um só lugar.”
- Três grupos: IR legado, Wi-Fi/IP e manutenção/sensores (em validação).
- Benefícios: inventário, conectividade, histórico, comandos auditáveis e alertas.
- Demonstração visual com dados simulados explicitamente marcados.
- CTA: solicitar piloto / cadastrar equipamento.
- Não prometer leitura de serpentina ou controle bidirecional para todo modelo.

### Landdash autenticado
- Visão de frota e filtros por cliente/local/modelo/protocolo.
- Cartão do split com origem e idade de cada dado.
- Controles dinâmicos pelo Capability Registry.
- Estado IR: “comando enviado; execução não confirmada”.
- Tela do nó: RSSI, uptime, firmware, lastSeen, saúde e driver.
- Tela de manutenção: NTC, curva, calibração, qualidade e evidências, só para canais validados.
- Histórico, auditoria, exportação e gestão de usuários/ativos.
- Mobile-first; desktop amplia a tabela sem alterar o modelo mental.

## 9. Plano de execução e gates

| Etapa | Entrega | Gate |
|---|---|---|
| 0 | Contratos Asset, DeviceNode, Capability e TelemetryEvent | Testes de esquema |
| 1 | Landdash com simuladores IR e Wi-Fi | UI/API e dados fictícios marcados |
| 2 | NODE-IR XIAO + emissor/receptor em bancada | Alcance, repetibilidade, consumo e logs |
| 3 | Driver Wi-Fi Midea | Evidência do modelo/firmware e API usada |
| 4 | NODE-MAINT + adaptador PCB | Pinagem, curva, proteção e não interferência |
| 5 | Piloto com máquinas reais | Relatório de campo, falhas e custo real |

## 10. Bloqueios para liberar hardware

- Identificar origem/manual do desenho dos adaptadores 2/4 pinos.
- Obter fotos legíveis da PCB e etiquetas da evaporadora, incluindo P/N e revisão.
- Medir/documentar alimentação sem carregar circuito desconhecido.
- Confirmar tipo, curva e topologia dos termistores.
- Projetar interposer que preserve controle original em falha/desconexão.
- Validar isolamento, distância, temperatura, umidade, antena e fixação.
- Validar modelo e revisão antes de chamar qualquer adaptador de universal.

**Regra:** XIAO é o MCU do nó demonstrador; o produto comercial é MCU + circuito de interface + chicote validado + firmware + perfil HVACLY + evidência de compatibilidade.
