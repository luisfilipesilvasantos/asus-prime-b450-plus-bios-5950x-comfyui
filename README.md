# Configuração BIOS ASUS Prime B450-Plus (Ryzen 9 5950X + 64 GB DDR4 a 3200 MHz)

---

## 1. Pergunta Inicial
**Utilizador:**
> Numa Asus prime b450 plus com passo dos 2400 mhz para os 3200 mhz sem PC Fazer random reboot com 5950x e 64gb de ddr4?

**Assistente:**
Para subir a memória de 2400 MHz para 3200 MHz numa **ASUS Prime B450-Plus** com um **Ryzen 9 5950X** e **64 GB de RAM** sem provocar reinícios aleatórios (*random reboots*), é preciso compensar dois fatores críticos nesta configuração específica:

1. **Carga elétrica no controlador de memória (IMC):** 64 GB (geralmente 2x32 GB Dual Rank ou 4x16 GB) exigem muito mais do controlador de memória do 5950X do que 16 GB ou 32 GB.
2. **VRM e topologia da B450:** A Prime B450-Plus é uma *board* de entrada/gama média-baixa que, com 64 GB + um CPU de 16 núcleos, tende a subalimentar o controlador de memória quando se ativa apenas o perfil D.O.C.P./XMP automático.

### 1. Verificar os Slots Físicos (Se usar 2 módulos de 32 GB)
Antes de mexer na BIOS, confirme que os dois pentes estão nos slots **A2 e B2** (o 2.º e o 4.º slots a contar do processador). Na topologia *Daisy-Chain* desta *board*, usar A1/B1 a 3200 MHz causa instabilidade garantida. *(Se usa 4 pentes de 16 GB, ignore este ponto e avance).*

### 2. Configuração na BIOS (Modo Avançado - `F7`)
Entre na BIOS (`Del` ou `F2` ao arrancar) e prima **`F7`** para entrar no **Advanced Mode**.

#### Passo A: Ativar o perfil base
1. Vá ao separador **Ai Tweaker**.
2. Em **Ai Overclock Tuner**, mude de `Auto` para **`D.O.C.P.`** (o equivalente ASUS ao XMP).
3. Em **Memory Frequency**, confirme que ficou selecionado **`DDR4-3200MHz`**.
4. Em **FCLK Frequency** (Infinity Fabric), defina manualmente para **`1600MHz`** (metade exata da frequência da RAM, para manter o rácio 1:1).

#### Passo B: Ajustar as Voltagens (O segredo para acabar com os *random reboots*)
O perfil D.O.C.P. ajusta a voltagem da RAM, mas deixa a voltagem do controlador do CPU em `Auto` (muitas vezes demasiado baixa para 64 GB). Desça na mesma página **Ai Tweaker**:

1. **DRAM Voltage:** Defina manualmente para **`1.35V`** (se o seu kit for de 1.35V; se continuar instável, pode subir com total segurança até **`1.38V`**).
2. **VDDCR SOC Voltage:** Mude de `Auto` para **`Manual`** ou **`Offset mode`** (consoante a versão da sua BIOS):
   * Se tiver opção **Manual**, coloque **`1.10V`** (seguro até 1.15V).
   * Se tiver apenas **Offset mode**, escolha sinal **`+`** e coloque um valor que resulte em ~1.10V (normalmente **`0.075V`** ou **`0.100V`**, verificando o valor atual à esquerda na BIOS).

#### Passo C: Estabilizar a Impedância e o Arranque (Crucial para 64 GB / 4 pentes)
Ainda em **Ai Tweaker**, entre em **DRAM Timing Control** (ou desça até às opções de *Termination*):
* **ProcODT:** Mude de `Auto` para **`43.6 ohm`** ou **`48 ohm`** (ajuda imenso a estabilizar kits de 64 GB em *boards* B450).
* **Command Rate (Cmd2T):** Se estiver em `1T` ou `Auto`, force para **`2T`** (ou ative o **Gear Down Mode = Enabled**). Com 64 GB, `1T` sem *Gear Down Mode* provoca bloqueios e *reboots* em *idle*.

#### Passo D: Evitar *Reboots* em Repouso (Idle)
Os Ryzen 5000 (especialmente o 5950X) em *boards* B450 sofrem por vezes de quedas bruscas de tensão quando o PC está em repouso ou tarefas leves após subir a RAM:
1. Vá ao separador **Advanced** > **AMD CBS** > **CPU Common Options** (ou **Power Supply Idle Control**).
2. Procure **Power Supply Idle Control** e mude de `Auto` para **`Typical Current Idle`**.

### 3. Nota Importante sobre os Módulos de Memória
Se os seus módulos de 64 GB forem **nativos JEDEC 2400 MHz** (isto é, pentes verdes/sem dissipador que **não** têm perfil XMP/D.O.C.P. de 3200 MHz gravado de fábrica), ativar o D.O.C.P. não vai aparecer ou não vai funcionar. Nesse caso:
* Muitos kits básicos de 2400 MHz não aguentam 3200 MHz sem relaxar muito as latências (ex: `CL22-22-22-52` a `1.35V`) ou podem nem sequer arrancar a 3200 MHz.
* Se ao guardar e sair (`F10`) o PC não arrancar, desligue da corrente ou faça curto-circuito nos dois pinos **CLRTC** na *motherboard* durante 5 segundos para repor a BIOS para 2400 MHz.

### 4. Como testar se ficou 100% estável (sem surpresas)
Depois de entrar no Windows/Linux a 3200 MHz:
1. Abra o **OCCT** (gratuito) e corra o teste de **Memory** durante 20 a 30 minutos.
2. Se não der erros nem reiniciar, deixe o PC em repouso (*idle*) durante algum tempo, pois é na transição de carga alta para repouso que o *SOC Voltage* insuficiente costuma causar o *reboot*.

**Resumo rápido dos valores a fixar:**
* **D.O.C.P.:** Ativado (`DDR4-3200MHz`)
* **FCLK:** `1600MHz`
* **DRAM Voltage:** `1.35V` (até `1.38V` se necessário)
* **SOC Voltage:** `1.10V`
* **Gear Down Mode:** `Enabled` (ou `2T`)
* **Power Supply Idle Control:** `Typical Current Idle`

---

## 2. Impacto no ComfyUI
**Utilizador:**
> No comfyui nota-se difereças com estas alteracoes?

**Assistente:**
No **ComfyUI**, a diferença entre 2400 MHz e 3200 MHz (com FCLK a 1600 MHz) **nota-se bastante em fases específicas do fluxo**, embora quase nada no momento puro em que a GPU está a gerar os passos (*steps*) da imagem ou vídeo.

Onde vai sentir a diferença na prática com 64 GB de RAM:

### 1. Onde se nota MUITO (Ganhos reais e visíveis)
* **Carregamento de modelos pesados e *offloading* (CPU ↔ GPU):**
  * Se usa modelos grandes (Flux, Wan 2.1, LTX-Video, Qwen-Image-Edit, etc.) ou executa o ComfyUI com `--lowvram` / `--cache-ram` a fazer troca constante de tensores entre os **64 GB de RAM do sistema** e a **VRAM das placas gráficas**, a largura de banda da memória sobe cerca de **33%** (de ~38 GB/s para ~51 GB/s).
  * Isso reduz diretamente os tempos mortos entre o carregamento do *Text Encoder* (T5/Qwen), o *UNet/Diffusion Model* e o *VAE*.
* **Descompressão e quantização (GGUF):**
  * Os modelos em formato GGUF são descomprimidos em tempo real pelo processador (**Ryzen 9 5950X**) na RAM antes ou durante a passagem para a GPU. O 5950X tem 16 núcleos que ficam "estrangulados" a 2400 MHz; a 3200 MHz com *Infinity Fabric* a 1600 MHz, a comunicação interna entre os dois *chiplets* (CCDs) do 5950X acelera 33%, tornando o *parsing* e a preparação dos modelos muito mais rápidos.
* **Decodificação VAE e pós-processamento (Vídeo / Upscale):**
  * Em fluxos de vídeo ou *upscaling* de alta resolução, quando o VAE faz *tiling* ou descarrega *frames* para a RAM do sistema para montar o vídeo final, a resposta do sistema e a velocidade de escrita/leitura em memória são visivelmente mais rápidas.

### 2. Onde NÃO se nota diferença
* **Velocidade de iteração pura (`it/s` ou `s/it`):**
  * Quando o modelo já está totalmente carregado dentro da VRAM da GPU e está apenas a calcular os *steps* do KSampler, o trabalho é 99% feito pela memória da placa gráfica (GDDR6). Aqui, a velocidade por *step* será praticamente idêntica.

### Resumo prático
Se os seus *workflows* no ComfyUI cabem todos na VRAM e nunca trocam modelos, o ganho será mínimo (apenas a abrir o ComfyUI e a carregar o *workflow* pela primeira vez).

Por outro lado, **se usa os 64 GB de RAM como extensão/cache para modelos grandes de imagem e vídeo**, vai notar o ComfyUI muito mais ágil, com menos engasgos e menos tempo de espera entre nós (*nodes*), além de tirar finalmente o rendimento real do Ryzen 9 5950X.

---

## 3. Verificação 1: Voltagens na BIOS
**Utilizador:**
> Esta correcto? *(Imagem: BIOS ASUS UEFI – Ai Tweaker com VDDCR SOC Voltage em Offset mode `+`, VDDCR SOC Offset Voltage em `Auto` e DRAM Voltage em `1.20000`)*

**Assistente:**
Ainda **não está pronto** — há dois ajustes incompletos nesta imagem da BIOS (ASUS UEFI BIOS Utility – Ai Tweaker):

1. **VDDCR SOC Offset Voltage está em `Auto`:** Selecionou `Offset mode` e sinal `+`, mas **VDDCR SOC Offset Voltage** continua em `Auto`. O valor atual lido do SOC é **`0.975V`**. Para chegar a ~`1.10V`, mude **VDDCR SOC Offset Voltage** de `Auto` para **`0.12500`** (ou **`0.10000`** para começar por ~`1.075V`).
2. **DRAM Voltage está em `1.20000` (1.200V):** Continua na tensão base JEDEC. Para estabilizar os 3200 MHz, mude **`1.20000`** para **`1.35000`** (1.35V).

### Como corrigir e verificar na BIOS
1. **Ajustar o SOC Offset (Ai Tweaker):** Selecione **VDDCR SOC Offset Voltage** (atualmente em `Auto`) e introduza **`0.12500`** (com **VDDCR SOC Offset Mode Sign** em `+`).
   * *Verificação:* O campo passa de `Auto` para `0.12500`.
2. **Subir a DRAM Voltage (Ai Tweaker):** Selecione o campo **`1.20000`** à direita de **DRAM Voltage** e altere para **`1.35000`**.
   * *Verificação:* O valor editável mostra `1.35000` (o valor atual à esquerda só muda após guardar e reiniciar).
3. **Guardar, reiniciar e confirmar tensões (F10):** Prima **`F10`** para guardar e reiniciar, volte a entrar na BIOS (`Del` ou `F2`) e vá a **Ai Tweaker**.
   * *Verificação:* A leitura atual de **VDDCR SOC Voltage** à esquerda deve rondar `1.10V` (ou subir face aos `0.975V` anteriores) e a frequência da memória deve estar nos 3200 MHz definidos anteriormente.

---

## 4. Verificação 2: Voltagens Corrigidas
**Utilizador:**
> E agora? *(Imagem: BIOS ASUS UEFI – Ai Tweaker com VDDCR SOC Offset Voltage em `0.12500` e DRAM Voltage em `1.35000`)*

**Assistente:**
Estes dois campos estão agora corretos nesta secção da BIOS: **VDDCR SOC Offset Voltage** está em `0.12500` (com sinal `+`) e **DRAM Voltage** está em `1.35000`.

### Para fechar a configuração e testar o arranque a 3200 MHz:
1. **Confirmar frequência e FCLK (Ai Tweaker):** Suba no separador **Ai Tweaker** (acima do que aparece na foto) e confirme que a frequência da memória está em **3200 MHz** e **FCLK Frequency** em **1600 MHz**.
   * *Verificação:* A frequência de memória mostra `3200MHz` (ou `DDR4-3200MHz`) e o FCLK está fixado em `1600MHz`.
2. **Guardar e reiniciar com F10 (BIOS):** Prima **`F10`** e confirme para guardar as alterações e reiniciar o computador.
   * *Verificação:* O PC arranca e entra no sistema operativo sem reiniciar em ciclo nem repor os valores por falha de *boot*.
3. **Validar leitura do SOC e estabilidade (BIOS / SO):** Se o arranque falhar ou o PC não der imagem, desligue a fonte/corrente e faça reset ao CMOS; se arrancar normalmente, valide a estabilidade com um teste de memória (ex.: OCCT Memory) e observe se deixa de haver *random reboots* em carga e em *idle*.
   * *Verificação:* A leitura real de **VDDCR SOC Voltage** sobe face aos `0.975V` anteriores e o teste de memória corre sem erros nem reinícios inesperados.

---

## 5. Verificação 3: Topo do Ai Tweaker e CPU Core Ratio
**Utilizador:**
> Edea correcto? *(Imagem: Topo do menu Ai Tweaker com AI Overclock Tuner em `D.O.C.P.`, Memory Frequency em `DDR4-3200MHz`, FCLK Frequency em `1600MHz` e CPU Core Ratio em `40.00`)*

**Assistente:**
Os ajustes principais de frecuencia y perfil D.O.C.P. en esta captura están bien configurados, pero hay un detalle muy importante en **CPU Core Ratio** que conviene revisar para evitar bloqueos o *reboots* inesperados.

En la parte superior izquierda se ve **Target DRAM Frequency: 3200MHz** y **Target FCLK Frequency: 1600MHz**, con **AI Overclock Tuner** en `D.O.C.P.`, el perfil **D.O.C.P DDR4-3200 16-20-20-3...** activo y **Memory Frequency** en `DDR4-3200MHz`. Sin embargo, **CPU Core Ratio** está fijado manualmente en `40.00` (4000 MHz en todos los núcleos), lo cual puede forzar todos los núcleos del procesador y generar inestabilidad al combinarlo con 64 GB de RAM en esta placa.

### Pasos para terminar de ajustar y probar
1. **Dejar CPU Core Ratio en Auto (Ai Tweaker):** Cambie **CPU Core Ratio** de `40.00` a **`Auto`** para que el procesador gestione sus frecuencias de fábrica de forma segura mientras prueba la memoria a 3200 MHz.
   * *Verificación:* El campo **CPU Core Ratio** muestra `Auto` y **Target CPU Speed** deja de mostrar una frecuencia fija forzada de `4000MHz`.
2. **Guardar cambios y reiniciar (Guardar BIOS):** Pulse **`F10`** y confirme para guardar los cambios en la BIOS y reiniciar el equipo.
   * *Verificación:* El equipo inicia sin reinicios en bucle ni mensajes de error de overclock fallido.
3. **Comprobar frecuencia activa y estabilidad (Sistema operativo):** Una vez dentro del sistema operativo, revise que la memoria funcione a 3200 MT/s (1600 MHz reales en herramientas de monitorización) y pase una prueba de memoria o carga normal con ComfyUI.
   * *Verificación:* El sistema se mantiene estable sin reinicios aleatorios ni pantallas azules o congelamientos durante el uso normal y en reposo.

---

## 6. Ajuste do CPU Core Ratio para Auto
**Utilizador:**
> O cpu ratio esta em manual

**Assistente:**
Na BIOS da ASUS, o campo **CPU Core Ratio** não tem uma opção separada chamada "Auto" num menu suspenso — ele muda entre **Manual** e **Auto** escrevendo diretamente no campo.

Para o repor em **Auto**:
1. **Repor o campo para Auto (Ai Tweaker):** Selecione o campo **CPU Core Ratio** (onde está escrito `40.00`), escreva **`Auto`** com o teclado e prima `Enter` (em algumas versões da BIOS, escrever `0` ou apagar o número e carregar em `Enter` também repõe `Auto`).
   * *Verificação:* O campo passa de `40.00` para `Auto` e **Target CPU Speed** no topo volta a mostrar a frequência base de fábrica (`3400MHz` no Ryzen 9 5950X).
2. **Guardar e reiniciar (F10):** Prima **`F10`** e confirme para guardar as alterações e reiniciar o sistema.
   * *Verificação:* O computador arranca normalmente sem bloqueios e o Precision Boost do 5950X volta a gerir os núcleos dinamicamente (até 4.9 GHz em carga leve, sem forçar 4.0 GHz fixos).

---

## 7. Submenu CPU Core Ratio (Per CCX)
**Utilizador:**
> Veio para aqui *(Imagem: Submenu `Ai Tweaker\CPU Core Ratio (Per CCX)` com Core VID, CCD0 CCX0 Ratio e CCD1 CCX0 Ratio em `Auto`)*

**Assistente:**
Entrou no submenu **Ai Tweaker\CPU Core Ratio (Per CCX)**, onde todos os campos já estão em `Auto`.

Para voltar atrás e guardar o que fez até agora:
1. **Voltar ao menu Ai Tweaker:** Clique em **← Ai Tweaker\CPU Core Ratio (Per CCX)** no topo da lista (ou prima `Esc`) para regressar ao menu principal do **Ai Tweaker**.
   * *Verificação:* O cabeçalho volta a mostrar apenas **Ai Tweaker** sem o subcaminho `Per CCX`.
2. **Confirmar CPU Core Ratio:** Na página principal do **Ai Tweaker**, verifique se o campo **CPU Core Ratio** já ficou em `Auto` ou se continua em `40.00`. Se ainda mostrar `40.00`, escreva `Auto` e prima `Enter`.
   * *Verificação:* **CPU Core Ratio** apresenta `Auto`.
3. **Guardar e reiniciar com F10:** Prima **`F10`** e confirme para guardar as alterações e reiniciar o computador.
   * *Verificação:* O sistema reinicia e entra normalmente no sistema operativo sem erros de arranque nem reinícios em ciclo.

---

## 8. Confirmação Final (Save & Reset)
**Utilizador:**
> Alteracoes feitas *(Imagem: Janela `Save & reset` com o resumo das alterações aplicadas)*

**Alterações confirmadas no ecrã da BIOS:**
* `Ai Overclock Tuner [Auto]->[D.O.C.P.]`
* `Memory Frequency [Auto]->[DDR4-3200MHz]`
* `FCLK Frequency [Auto]->[1600MHz]`
* `CPU Core Ratio [40.00]->[Auto]`
* `DRAM CAS# Latency [Auto]->[16]`
* `Trcdrd [Auto]->[20]`
* `Trcdwr [Auto]->[20]`
* `DRAM RAS# PRE Time [Auto]->[20]`
* `DRAM RAS# ACT Time [Auto]->[39]`
* `VDDCR SOC Voltage [Auto]->[Offset mode]` (com offset `+0.12500V` e `DRAM Voltage` a `1.35000V`)

**Assistente:**
O resumo do **Save & reset** está coerente e aplicado: o perfil D.O.C.P. DDR4-3200 ficou ativo, o FCLK subiu para `1600MHz`, o `CPU Core Ratio` regressou a `Auto`, os *timings* principais aplicaram-se e o `VDDCR SOC Voltage` entrou em `Offset mode` (junto com as restantes alterações feitas nos passos anteriores).

Pode confirmar em **Ok** para guardar e reiniciar.

### Como confirmar depois de reiniciar
1. **Confirmar que o PC entra no sistema sem falhas (Arranque):** Deixe o computador concluir o POST e carregar o sistema operativo após clicar em **Ok**.
   * *Verificação:* O sistema arranca sem ecrã preto prolongado, sem reinícios em ciclo nem mensagem de falha de memória/overclock.
2. **Verificar a frequência real da RAM (Sistema operativo):** No sistema operativo, confirme que a memória está a operar a **3200 MT/s** (ou **1600 MHz** de frequência base DDR) e que a capacidade total de 64 GB continua disponível.
   * *Verificação:* A ferramenta de sistema ou monitorização mostra 3200 MT/s (1600 MHz) e ~64 GB reconhecidos sem avisos de correção ou erro.
3. **Testar em carga e em repouso (Estabilidade):** Corra um teste de memória (como o OCCT Memory) e experimente o ComfyUI com os seus *workflows* habituais, observando também o comportamento em *idle*.
   * *Verificação:* Não ocorrem *random reboots*, congelamentos nem erros no teste de memória.

*Nota de recuperação:* Se o PC não arrancar ou voltar a reiniciar sozinho, entre na BIOS e experimente subir ligeiramente a tensão DRAM (por exemplo para `1.36V`–`1.38V`) ou ajustar o `SOC Offset` / `ProcODT` caso o controlador dos 64 GB precise de margem extra.