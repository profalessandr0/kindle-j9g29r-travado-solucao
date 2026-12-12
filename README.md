# Kindle básico 10ª geração (J9G29R) travado na tela "O seu Kindle está sendo reiniciado" — SOLUÇÃO

**Relato de reparo — 12/12/2026 — Barretos/SP, Brasil**
*Report in Portuguese, with an English version below.*

## Sintoma

Kindle básico 10ª geração (2019), modelo **J9G29R**, congelado na tela *"O seu Kindle está sendo reiniciado"*, sem barra de progresso. O aparelho havia ficado **muito tempo desligado**. O LED acendia ao carregar (laranja → verde), mas o aparelho não partia, a tela nunca se redesenhava e o computador **não reconhecia** o Kindle por USB.

> O mesmo defeito já havia ocorrido uma vez, e se resolvera com descarga e carga completas.

## O que NÃO resolveu

- Segurar o botão de energia por 40–60 segundos (várias vezes);
- Desconectar a bateria por 5 minutos (duas vezes);
- Trocar o cabo USB — atenção: um dos cabos estava defeituoso e produzia "sons de conexão" fantasmas, sem nada ligado a ele;
- Aguardar a carga completa.

## Diagnóstico

- Bateria medida com multímetro: **4,13 V — célula saudável** (Desay 26S1019-Y, 3,8 V / 1040 mAh). Não era a bateria.
- Conector USB da placa íntegro, soldas firmes.
- **Causa: o circuito de energia (PMIC) travado**, após descarga profunda e prolongada. As desconexões breves não escoavam a carga residual dos capacitores, e o circuito permanecia no estado travado.

## A SOLUÇÃO — escoamento completo da carga residual

1. Abrir a tampa traseira com ferramenta plástica, com cuidado com o cabo flexível laranja da borda esquerda;
2. **Desconectar a bateria** da placa;
3. Com a bateria fora, **segurar o botão de energia por 60 segundos**;
4. Com a bateria **ainda desconectada**, encostar por **cerca de 1 segundo** uma pinça metálica **nos dois terminais do conector da bateria, do lado da PLACA** — isso escoa a carga residual dos capacitores;
5. Aguardar cerca de 2 minutos;
6. **Reconectar a bateria** e pressionar o botão de energia.

**Resultado imediato:** a tela piscou e se redesenhou → logotipo Kindle → barra de progresso → "Modo de unidade USB" ao ligar no computador → **tela inicial com a biblioteca intacta**, bateria a 94%, Wi-Fi funcionando. Sem perda de dados, sem regravação de firmware, sem peças, sem custo.

Em resumo, nas palavras de quem fez: *"desliguei a bateria, esperei um tempo e liguei os polos — aí iniciou."*

## ⚠️ SEGURANÇA — LEIA ANTES

- **NUNCA** feche curto nos terminais **da bateria**: risco de aquecimento violento e incêndio.
- O contato do passo 4 é feito **somente nos terminais vazios do conector, na placa, com a bateria removida** — ali restam apenas alguns segundos de carga residual de capacitores.
- Não toque em nenhum outro ponto da placa com a pinça.

## Prevenção

- Carga de manutenção a cada 4–6 semanas, mesmo sem uso;
- Nunca guardar o aparelho descarregado; se a bateria zerar, recarregar no mesmo dia;
- Para guardar por longo período: carga entre 60% e 80%, modo avião ligado, longe do calor;
- No uso corrente, recarregar ao redor dos 20%.

---

# EN — Kindle Basic 10th gen (J9G29R) stuck on "Your Kindle is restarting" — FIX

**Repair report — 2026-12-12 — Barretos/SP, Brazil**

## Symptom

Kindle Basic 10th generation (2019), model **J9G29R**, frozen on the *"Your Kindle is restarting"* screen, with no progress bar. The device had been **left unused for a long time**. The LED lit while charging (orange → green), but the device would not boot, the screen never redrew, and the computer **did not recognize** it over USB. The same fault had happened once before and had cleared with a full discharge and recharge.

## What did NOT fix it

- Holding the power button for 40–60 seconds (several times);
- Disconnecting the battery for 5 minutes (twice);
- Swapping USB cables — beware: one faulty cable produced ghost "connected" sounds with nothing attached to it;
- Waiting for a full charge.

## Diagnosis

- Battery measured with a multimeter: **4.13 V — healthy cell** (Desay 26S1019-Y, 3.8 V / 1040 mAh). Not the battery.
- The board's USB connector was intact, solder joints firm.
- **Root cause: the power circuit (PMIC) was latched** after the long, deep discharge. Brief battery disconnects did not drain the capacitors' residual charge, so the circuit stayed latched.

## THE FIX — full residual-charge drain

1. Open the back cover with a plastic tool, minding the orange flex cable on the left edge;
2. **Disconnect the battery** from the board;
3. With the battery out, **hold the power button for 60 seconds**;
4. With the battery **still disconnected**, briefly touch (**~1 second**) metal tweezers across **both terminals of the battery connector, on the BOARD side** — this drains the capacitors' residual charge;
5. Wait about 2 minutes;
6. **Reconnect the battery** and press the power button.

**Immediate result:** the screen flashed and redrew → Kindle logo → progress bar → "USB drive mode" when plugged into the computer → **home screen with the library intact**, battery at 94%, Wi-Fi working. No data loss, no firmware reflash, no parts, no cost.

## ⚠️ SAFETY — READ FIRST

- **NEVER** short the terminals **of the battery itself**: risk of violent heating and fire.
- Step 4 touches **only the empty connector terminals on the board, with the battery removed** — only a few seconds of capacitor residual charge remain there.
- Do not touch any other point of the board with the tweezers.

## Prevention

- Maintenance charge every 4–6 weeks, even when unused;
- Never store the device discharged; if it hits zero, recharge the same day;
- For long storage: 60–80% charge, airplane mode on, away from heat;
- In regular use, recharge at around 20%.
