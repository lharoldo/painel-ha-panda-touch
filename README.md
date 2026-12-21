# painel-ha-panda-touch

A **BigTreeTech Panda Touch** foi feita para ser tela de impressora 3D Bambu Lab. Por dentro é um ESP32-S3 com tela de 5" sensível ao toque, e aqui ela virou **painel de parede do Home Assistant** com [ESPHome](https://esphome.io) + [LVGL](https://esphome.io/components/lvgl/).

- 6 botões grandes (4 luzes/tomadas, TV, ar-condicionado), com o estado real vindo do Home Assistant;
- **alerta de tela cheia** (vermelho, brilho no máximo) quando um `binary_sensor` liga — aqui, o interfone da portaria tocando;
- tudo local pela API nativa do ESPHome (cifrada), sem nuvem.

## Hardware

| Item | Detalhe |
|---|---|
| SoC | ESP32-S3, 16 MB flash, 8 MB PSRAM octal |
| Tela | 5", 800×480, RGB paralelo (`mipi_rgb`, modelo `RPI`) |
| Toque | GT911 (I²C) |
| Brilho | PWM no GPIO21 (`ledc`) |
| Alimentação | **fonte 5 V / 2 A** (na USB de notebook dá brownout) |

## Arquitetura

```mermaid
flowchart LR
    HA[Home Assistant] -- "estado (binary_sensor homeassistant)" --> PT[Panda Touch<br/>ESPHome + LVGL]
    PT -- "homeassistant.action<br/>switch.toggle / script.*" --> HA
    HA -- "binary_sensor de alerta" --> PT
    PT -- "API nativa cifrada (Wi-Fi)" --- HA
```

```
┌───────────────┬───────────────┬───────────────┐
│  Luz Quarto   │     Sofá      │  Laboratório  │
├───────────────┼───────────────┼───────────────┤
│    Lustre     │    TV Sala    │ Ar-condicion. │
│               │               │ [Liga][Desl.] │
└───────────────┴───────────────┴───────────────┘
   botão aceso (amarelo) = entidade ligada no HA
```

## Como usar

1. **Guarde o firmware original** (para voltar a ser tela de impressora):
   ```bash
   esptool --port /dev/ttyACM0 read-flash 0x0 0x1000000 pandatouch-original-16MB.bin
   ```
2. **Configure**: `cp secrets.yaml.example secrets.yaml` e preencha. Troque as entidades no bloco `substitutions:` do `pandatouch.yaml`.
3. **Compile e grave** (a primeira vez pela USB, depois por OTA):
   ```bash
   esphome run pandatouch.yaml
   ```
4. **No Home Assistant**: adicione o dispositivo na integração ESPHome e ligue a opção **"Permitir que o dispositivo execute ações do Home Assistant"** (sem ela os botões não fazem nada).

Para voltar ao firmware original: `esptool write-flash 0x0 pandatouch-original-16MB.bin`.

## Lições aprendidas

- **Tela piscando preto**: o componente `display` redesenhava e limpava a tela por cima do LVGL. Resolveu com `update_interval: never` e `auto_clear_enabled: false`.
- **Brownout na USB do notebook**: a placa reiniciava a cada ~20 s, pior com o brilho em 100 % e `power_save_mode: none`. Precisa de fonte de 5 V / 2 A.
- **`power_save_mode: none`** custa um pouco de energia, mas sem ele o alerta de tela cheia chegava com segundos de atraso.
- **Aparelho sem estado confiável** (ar-condicionado comandado por infravermelho) ganhou dois botões, Liga e Desliga, em vez de um toggle que mostraria um estado falso.
- **Compilar o ESP-IDF dentro de uma pasta que já é repositório git** quebra: o IDF tenta clonar submódulos no repositório errado. Saída: `export GIT_CEILING_DIRECTORIES=$HOME/.cache/esphome/idf/frameworks:$PWD`.
- **`substitutions`** deixam o YAML reaproveitável: as entidades ficam num bloco só no topo.

## Créditos

Pinagem da tela e do toque levantada pela comunidade do Home Assistant: [BTT Panda Touch ESPHome conversion](https://community.home-assistant.io/t/btt-panda-touch-esphome-ha-dashboard-conversion/1026634).

## Licença

MIT — veja [LICENSE](LICENSE).
