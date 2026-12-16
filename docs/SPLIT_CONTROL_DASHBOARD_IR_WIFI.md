# HVACLY Split Control — Dashboard, IR legado e Wi-Fi moderno

**Status:** proposta de produto / especificação inicial  
**Branch:** `feat/split-control-dashboard-ir-wifi`  
**Escopo:** monitoramento e controle operacional de aparelhos split.  
**Princípio:** uma experiência única no dashboard; drivers e capacidades específicos por equipamento.

## 1. Objetivo do produto

O HVACLY deve permitir cadastrar, monitorar e operar aparelhos split antigos e modernos por uma interface única, responsiva e mobile-first.

Dois caminhos de integração são suportados:

- **Legado IR:** gateway com transmissor infravermelho e biblioteca de códigos por fabricante/modelo.
- **Moderno Wi-Fi/IP:** integração local ou em nuvem por SDK/API oficial quando disponível; drivers comunitários somente quando identificados como não oficiais e habilitados explicitamente.

O dashboard não deve presumir que todos os equipamentos oferecem os mesmos dados ou comandos. Cada aparelho publica suas capacidades reais.

## 2. Arquitetura lógica

```text
Split legado                         Split moderno
    |                                      |
controle IR / códigos                 Wi-Fi / LAN / cloud API
    |                                      |
IR Gateway + emitter                  Manufacturer driver
    |                                      |
    +------------ HVACLY Device Adapter ---+
                         |
                 Capability Registry
                         |
                  HVACLY Core/API
                         |
                  MQTT + Event Store
                         |
               Dashboard web/mobile
                         |
               Relatórios / diagnóstico
```

### Camadas

1. **Transport:** IR, Wi-Fi/LAN, API cloud e futuramente interfaces cabeadas autorizadas.
2. **Driver:** protocolo específico, autenticação, codificação/decodificação e tratamento de erros.
3. **Device Adapter:** converte eventos e comandos do driver para o contrato HVACLY.
4. **Capability Registry:** declara o que o equipamento realmente suporta.
5. **Core:** identidade do ativo, telemetria, estado, comandos, auditoria e histórico.
6. **Dashboard:** experiência única que adapta os controles às capacidades disponíveis.

## 3. Contrato de capacidades

Cada equipamento deve declarar capacidades individualmente, sem inferência pelo fabricante:

- `power`: liga/desliga;
- `mode`: auto, cool, heat, dry, fan — somente valores suportados;
- `target_temperature`: setpoint e limites suportados;
- `fan_speed`: velocidades disponíveis;
- `swing`: oscilação vertical/horizontal, se suportada;
- `ambient_temperature`: temperatura ambiente medida;
- `coil_temperature`: temperatura de serpentina, somente quando exposta por fonte confiável;
- `fault_codes`: códigos e estados de falha;
- `energy`: consumo/energia, somente com fonte e unidade identificadas;
- `schedule`: programação, se suportada.

Cada capacidade possui estado `SUPPORTED`, `UNSUPPORTED`, `UNKNOWN` ou `NOT_CONFIGURED`, mais a origem da evidência.

## 4. Estado observado versus comando enviado

É obrigatório separar:

- **desired state:** estado solicitado pelo usuário;
- **command state:** comando enviado pelo gateway;
- **reported state:** estado reportado pelo equipamento ou por telemetria;
- **inferred state:** estimativa baseada em IR ou outra evidência indireta.

Em equipamentos IR unidirecionais, o envio de um comando **não confirma** que o split recebeu ou executou a ação. O dashboard deve mostrar "comando enviado / confirmação indisponível" até existir feedback independente.

Para IR, preferir comandos que transmitam o estado completo (power, mode, setpoint, fan, swing) quando o protocolo do controle exigir quadros de estado completos. Não assumir que todos os controles IR usam o mesmo protocolo.

## 5. Perfis de integração

### 5.1 Legado IR

Hardware de referência: gateway Wi-Fi com MCU (por exemplo ESP32), emissor IR, driver de LED/transistor dimensionado e alimentação protegida.

Requisitos:
- biblioteca de protocolos e códigos por fabricante/modelo;
- cadastro de modelo do controle remoto e método de descoberta;
- configuração de posição, alcance e teste de emissão;
- fila de comandos, rate limit e registro de envio;
- estado inferido separado do estado confirmado;
- suporte a receptor IR opcional para aprendizado/validação, quando legal e tecnicamente adequado;
- sensor externo opcional apenas quando a medição não estiver disponível no equipamento.

Limites:
- IR não fornece telemetria de retorno por si só;
- temperatura medida pelo controle remoto (I Feel/Follow Me) não deve ser confundida com leitura da serpentina;
- sem sensor/feedback, não declarar estado real confirmado.

### 5.2 Moderno Wi-Fi/IP

Ordem de preferência:
1. SDK/API oficial do fabricante e escopos autorizados;
2. protocolo local documentado pelo fabricante;
3. integração comunitária isolada, explicitamente marcada como não oficial e sujeita a quebra;
4. IR como fallback, se o modelo também aceitar controle IR.

Requisitos:
- autenticação e segredos fora do repositório;
- suporte a LAN offline quando o fabricante permitir;
- renovação/expiração de tokens e tratamento de rate limits;
- proveniência por campo: local, cloud, app, driver ou sensor;
- versionamento do driver e compatibilidade por modelo/firmware;
- não prometer temperatura de serpentina ou T1/T2/T3 se a interface não expuser esses canais.

### 5.3 Sensores e interfaces de manutenção

Leituras de NTC originais ou barramentos internos são uma integração de manutenção separada. Só podem ser ativadas após documentação do conector, revisão da placa, pinagem, níveis elétricos, curva do sensor e validação de que a interface não perturba o controle original. O primeiro protótipo Midea T1/T2 permanece em trilha de pesquisa e não é pré-requisito para o dashboard IR/Wi-Fi.

## 6. Dashboard — experiência principal

### 6.1 Visão de frota

- quantidade de splits cadastrados;
- online/offline/desconhecido;
- legado IR versus Wi-Fi;
- estado de operação conhecido;
- alertas e falhas recentes;
- filtros por cliente, unidade, local, fabricante e modelo.

### 6.2 Cartão do equipamento

Exibir:
- nome/identificador e localização;
- fabricante, modelo e tipo de integração;
- conectividade e última comunicação;
- estado de energia: ligado/desligado/desconhecido;
- modo, setpoint e ventilação, quando suportados;
- temperatura ambiente e serpentina, somente se medidas/reportadas;
- origem e timestamp de cada dado;
- qualidade/estado de confirmação.

### 6.3 Painel de controle

Controles dinâmicos conforme as capacidades:
- ligar/desligar;
- modo de operação;
- setpoint;
- velocidade do ventilador;
- swing;
- enviar/aplicar;
- feedback de envio, confirmação ou ausência de confirmação.

Não mostrar controles não suportados. Para IR sem retorno, exibir aviso persistente de que o comando foi transmitido, mas a execução não foi confirmada.

### 6.4 Histórico e diagnóstico

- timeline de comandos e respostas;
- temperatura e setpoint em séries separadas;
- desconexões e falhas;
- alterações manuais versus automações;
- exportação de relatório com origem e timestamp;
- distinção entre medição, cálculo, inferência e hipótese.

## 7. Modelo de dados mínimo

Entidades:
- `Asset`: equipamento split e identidade física;
- `DeviceNode`: gateway e firmware;
- `Integration`: IR, Wi-Fi/LAN, cloud, sensor;
- `DriverProfile`: fabricante, modelo, protocolo e versão;
- `Capability`: funções suportadas e evidência;
- `TelemetryEvent`: valor, unidade, instante, origem e qualidade;
- `Command`: solicitação, payload normalizado, destino, resultado e ator;
- `StateSnapshot`: desired/reported/inferred state;
- `Evidence`: documento, URL, hash, medição, revisão e timestamp.

Toda telemetria deve conter pelo menos assetId, nodeId, channelId, quantity, value, unit, measuredAt, receivedAt, source e quality.

## 8. Segurança e confiabilidade

- credenciais e tokens nunca entram no Git;
- MQTT autenticado e TLS quando aplicável;
- autorização por usuário, organização, ativo e ação;
- trilha de auditoria para cada comando;
- proteção contra repetição e duplicação de comandos;
- limites de frequência e timeout por driver;
- comandos HVAC não devem alterar proteções internas, parâmetros de compressor ou funções de segurança;
- perda do gateway não pode impedir o controle original por controle remoto físico;
- firmware com atualização assinada e recuperação segura, quando implementado.

## 9. Roadmap incremental

### Fase A — Dashboard funcional com simulador
- modelo de ativo e capabilities;
- dashboard mobile-first;
- controle simulado;
- histórico de eventos e auditoria;
- estados desired/reported/inferred.

### Fase B — Gateway IR legado
- ESP32 gateway Wi-Fi + emissor IR;
- primeiro protocolo e perfil de equipamento selecionado em bancada;
- confirmação visual de emissão e estado não confirmado;
- testes de alcance e repetibilidade.

### Fase C — Integração Wi-Fi moderna
- driver Midea como primeiro perfil de pesquisa;
- verificar compatibilidade real do modelo e EU-SK105;
- preferir interface oficial/autorizada;
- separar dados SmartHome de telemetria interna;
- expandir por fabricante somente com evidência.

### Fase D — Manutenção e sensores originais
- pesquisa Midea T1/T2;
- interposer somente após validação elétrica;
- calibração e VUC gate;
- não bloquear a entrega do dashboard por esta fase.

## 10. Critérios de aceite do MVP

1. Cadastrar um split legado IR e um split Wi-Fi no mesmo dashboard.
2. Mostrar capacidades distintas por equipamento.
3. Enviar comandos apenas quando a capacidade estiver habilitada.
4. Exibir claramente comando enviado versus estado confirmado.
5. Registrar ator, horário, equipamento, driver e resultado de cada comando.
6. Exibir online/offline com lastSeen e sem inventar telemetria.
7. Funcionar em viewport mobile.
8. Ter simulador determinístico para testes sem hardware.
9. Testar contratos de driver, capacidades, comandos e eventos.
10. Não armazenar credenciais em código ou logs.

## 11. Fora do escopo do MVP

- controle direto de compressor ou proteções;
- escrita em barramentos internos sem documentação e autorização;
- inferir temperatura de serpentina a partir do setpoint;
- tratar comando IR como confirmação de execução;
- prometer compatibilidade universal sem perfil e testes por modelo.

## 12. Primeira unidade de referência

Equipamento de laboratório já identificado no projeto de documentação:
- evaporadora Midea 42AFVCI18S5;
- condensadora Midea 38TVCI18S5;
- EU-SK105 reportado, compatibilidade com variante/firmware ainda a validar.

Esse ativo será um perfil de validação Wi-Fi, não uma promessa de que T1/T2 estejam disponíveis via módulo. Para o caminho legado, selecionar um split com controle IR e protocolo identificável como segunda unidade de teste.

## 13. Regra de produto

**Uma interface HVACLY, múltiplos drivers, capacidades explícitas e evidência por dado.**

O dashboard é o produto principal. Hardware, drivers e sensores são meios de conectar cada split sem fragmentar a experiência do técnico.
