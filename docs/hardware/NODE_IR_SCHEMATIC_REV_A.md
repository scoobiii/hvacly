# HVACLY NODE-IR — esquemático preliminar Rev. A

Status: engenharia de bancada; não liberar fabricação em série.
MCU: Seeed Studio XIAO ESP32-C3.
Objetivo: gateway IR unidirecional com recepção opcional para aprendizagem.
Alimentação do protótipo: 5 V SELV por USB-C. Não derivar alimentação da PCB do split.

## 1. Fronteira funcional

- Emissor IR 940 nm com transistor low-side; GPIO não alimenta o LED.
- Receptor demodulador 38 kHz alimentado em 3,3 V.
- Wi-Fi 2,4 GHz para comunicação HVACLY.
- Sem ligação elétrica com a PCB do ar-condicionado.
- O controle remoto original continua funcional.
- Emissão IR não confirma que o split recebeu/executou o comando.

## 2. Esquemático textual / netlist funcional

    +5V_USB
      |
      +-- F1 PTC (dimensionar após medir corrente)
      |
      +-- D1 proteção contra inversão
      |
      +-- +5V_PROT -------------------------------+
      |                                           |
      |                                      R_LED 68R / 1%
      |                                           |
      |                                      D_IR TSAL6200
      |                                           |
      |                                      Q1 BC817-40
      |                                           |
      |                                          GND
      |
      +-- U1 XIAO ESP32-C3
             D2 / GPIO4 -- R_B 1k -- base Q1
                                  |
                               R_PD 100k
                                  |
                                 GND

    3V3 -- R_RX 100R -- VS U2 TSOP38238
                            |
                         C_RX 100nF
                            |
                           GND
    U2 OUT ---------------- D1 / GPIO3
    U2 GND ---------------- GND

    C_IN 10uF + 100nF entre +5V_PROT e GND junto ao driver.

### Pinagem proposta da XIAO

| XIAO | ESP32-C3 | Função | Observação |
|---|---|---|---|
| D2 | GPIO4 | IR_TX | PWM/LEDC; fora dos pinos de strapping |
| D1 | GPIO3 | IR_RX | Entrada digital do receptor |
| 3V3 | — | VCC_TSOP | Não alimentar o LED IR |
| 5V | VBUS | Entrada 5 V | Seguir orientação Seeed da placa/revisão |
| GND | — | referência local | Não conectar à PCB do split |

Evitar D8/GPIO8 e D9/GPIO9, relacionados ao boot/strapping. Evitar D6/GPIO21 nesta revisão por comportamento UART durante o arranque.

## 3. Valores iniciais e justificativa

| Ref. | Valor/peça | Função | Estado |
|---|---|---|---|
| U1 | Seeed XIAO ESP32-C3 | MCU Wi-Fi/BLE | Selecionado |
| D_IR | Vishay TSAL6200, 940 nm | Emissor | Candidato |
| Q1 | BC817-40 | Driver NPN low-side | Candidato; validar footprint |
| R_LED | 68 Ω, 1%, 0,25 W | Limita corrente do LED | Inicial; medir corrente real |
| R_B | 1 kΩ | Corrente de base | Inicial |
| R_PD | 100 kΩ | Mantém Q1 desligado no reset | Inicial |
| U2 | Vishay TSOP38238 | Receptor 38 kHz | Selecionado |
| R_RX | 100 Ω | Filtragem/proteção alimentação U2 | Dentro da faixa sugerida |
| C_RX | 100 nF | Desacoplamento U2 | Colocar junto aos pinos |
| C_IN | 10 µF + 100 nF | Desacoplamento de entrada | Inicial |
| F1 | PTC resetável | Proteção de alimentação | Dimensionar após medição |

Estimativa de corrente do emissor, assumindo 5 V, Vf≈1,35 V e VCE(sat)≈0,2 V:
I ≈ (5 − 1,35 − 0,2) / 68 = 50,7 mA.
É uma estimativa inicial. Medir corrente de pico, forma de onda e temperatura no protótipo. O resistor de 68 Ω dissipa aproximadamente 0,18 W se conduzisse continuamente a 50,7 mA; usar 0,25 W no mínimo e validar duty cycle e temperatura.

O TSAL6200 é emissor 940 nm. O TSOP38238 é receptor demodulado de 38 kHz, pinagem 1=OUT, 2=GND, 3=VS. O fabricante recomenda desacoplamento e resistor série de alimentação na aplicação. Confirmar orientação física do encapsulamento antes da montagem.

## 4. Conectores

- J1: alimentação USB-C da XIAO.
- J2: LED IR externo, 2 vias: IR_LED_A e IR_LED_K_SW. Marcar polaridade.
- J3: receptor IR, 3 vias: 3V3, GND, IR_RX_OUT.
- J4: debug/fabricação.

J2/J3 não são conectores de evaporadora. Não existe conector HVAC universal neste NODE-IR.

## 5. Layout e mecânica

- Manter antena da XIAO fora da sombra de cobre, metal e chicotes; respeitar keep-out Seeed.
- Posicionar TSOP atrás de janela IR transmissiva.
- Apontar LED emissor ao receptor do split; validar campo de visão e fixação.
- Separar retorno pulsado do LED da referência do receptor.
- Manter transistor e resistor longe do receptor.
- Caixa não deve bloquear janela óptica nem pressionar antena.
- Invólucro da foto é referência mecânica, não desenho liberado.

## 6. Testes de bancada obrigatórios

1. Verificar curto, polaridade e consumo antes de inserir a XIAO.
2. Confirmar 5 V e 3,3 V sob Wi-Fi ativo e emissão IR.
3. Medir corrente do LED, forma de onda e temperatura.
4. Verificar portadora selecionável e temporização com osciloscópio/analisador lógico.
5. Validar TSOP com controle remoto real; TSOP38238 é variante 38 kHz, não receptor universal.
6. Verificar interferência entre transmissão, recepção e Wi-Fi.
7. Testar alcance/orientação em split identificado.
8. Registrar firmware, fotos, instrumentos, timestamps e hashes.

## 7. Gates

- G0 schematic review: footprints, polaridades e pinout.
- G1 electrical bench: consumo, corrente IR, térmica, reset e boot.
- G2 optical bench: alcance, ângulo, portadora, recepção e interferência.
- G3 equipment profile: protocolo e comandos em split de laboratório.
- G4 field pilot: instalação e operação prolongada.

Até G3, o NODE-IR é protótipo de bancada. Não declarar compatibilidade por marca sem perfil e evidência.

## 8. Fontes técnicas

- Seeed XIAO ESP32-C3: https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/
- Pinout interativo Seeed: https://www.seeedstudio.com/xiao-series-page/playground/pinout/?board=c3
- Vishay TSAL6200: https://www.vishay.com/en/product/81010/
- Datasheet TSAL6200: https://www.vishay.com/docs/81010/tsal6200.pdf
- Vishay TSOP38238: https://www.vishay.com/en/product/82491/
- Datasheet TSOP382/384: https://www.vishay.com/docs/82491/tsop382.pdf
- ESP32-C3 datasheet: https://www.espressif.com/sites/default/files/documentation/esp32-c3_datasheet_en.pdf

## 9. Itens ainda não congelados

Footprints, dimensões da carrier PCB, MPN final do transistor, proteção ESD, filtro de alimentação, caixa, fixação, alcance e BOM cotada. O arquivo de produção KiCad só deve ser congelado após revisão do esquemático e footprints reais.
