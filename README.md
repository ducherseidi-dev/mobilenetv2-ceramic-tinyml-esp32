# MobileNetV2 para classificação de defeitos em placas cerâmicas no ESP32-S3

Esta pesquisa avalia o uso de uma arquitetura leve baseada na MobileNetV2 ($\alpha = 0{,}35$) para classificar placas cerâmicas em duas classes (`com_defeitos` e `sem_defeitos`) no contexto de controle de qualidade industrial na borda (*TinyML*). O estudo analisa o compromisso entre desempenho preditivo, uso de memória e latência ao aplicar quantização pós-treinamento (PTQ) de *Float32* para inteiros de 8 bits (*INT8*).

O fluxo de trabalho experimental realiza o pré-processamento ($96\times96$ píxeis em escala de cinza), o treinamento via aprendizado por transferência em GPU e a quantização na plataforma Edge Impulse Studio, visando à exportação da biblioteca C/C++ para execução local no microcontrolador ESP32-S3 integrado a sensor infravermelho reflexivo, câmera e atuador de triagem.

## Conjunto de dados

O conjunto de dados binário contém **4.572 imagens** balanceadas (50% por classe), divididas em **4.000 imagens de treinamento** (2.000 `com_defeitos` e 2.000 `sem_defeitos`) e **572 imagens de teste isolado** (286 `com_defeitos` e 286 `sem_defeitos`). Para evitar vazamento de dados (*data leakage*), o aumento de dados (*data augmentation*) foi aplicado exclusivamente sobre o conjunto de treinamento via Roboflow, mantendo o conjunto de teste composto apenas por amostras inéditas.

As imagens de entrada são redimensionadas para $96\times96$ píxeis (*Fit shortest axis*) e convertidas para escala de cinza, reduzindo o vetor de entrada de 27.648 (RGB) para 9.216 atributos. Veja os detalhes em [dados/README.md](dados/README.md).

<p align="center">
  <img src="docs/imagens/impulse_pipeline.png" alt="Fluxo de processamento Impulse" width="90%">
</p>

## Avaliação e estimativa para ESP32-S3

No conjunto de teste isolado (572 peças), o modelo original em **Float32** classificou corretamente **561 das 572 imagens (98,08%)**, com F1-score ponderado de **0,98** e taxa de falsos negativos de **0,7%**. Após a quantização pós-treinamento para **INT8**, o modelo classificou corretamente **541 das 572 imagens (94,58%)**, mantendo F1-score ponderado de **0,97** e taxa de falsos negativos de **1,7%**.

Na estimativa de execução embarcada (perfil de referência ESP32 a 240 MHz no Edge Impulse Studio), a quantização INT8 reduziu o tempo total estimado de **4.400 ms para 1.240 ms** (-71,8%), o pico de RAM de **551,0 KB para 202,3 KB** (-63,3%) e a ocupação de memória Flash de **1,6 MB para 531,7 KB** (-67,5%), viabilizando a alocação dentro da SRAM interna de 512 KB do ESP32-S3.

<table>
  <tr>
    <td align="center">
      <img src="docs/imagens/matriz_float32.png" alt="Matriz de confusão Float32" width="100%"><br>
      <sub>Modelo Float32 (98,08%)</sub>
    </td>
    <td align="center">
      <img src="docs/imagens/matriz_int8.png" alt="Matriz de confusão INT8" width="100%"><br>
      <sub>Modelo quantizado INT8 (94,58%)</sub>
    </td>
  </tr>
</table>

Veja os [experimentos de treinamento](treinamento/README.md), os [relatórios de avaliação e benchmark Float32 vs. INT8](resultados/README.md) e o [artigo técnico da disciplina](docs/artigo_sbc.pdf).

## Fluxo do projeto e reprodução

- `treinamento/`: documenta a configuração do *Impulse*, os hiperparâmetros da `MobileNetV2 96x96 0.35` (16 neurônios na camada densa, *dropout* 0,1, Adam, taxa de aprendizado `0.0005`, 20 ciclos) e os resultados da validação interna.
- `resultados/`: reúne a comparação quantitativa entre `Float32` e `INT8` no conjunto de teste isolado e as estimativas de RAM, Flash e latência.
- `docs/`: contém o artigo em formato SBC elaborado para a disciplina e as capturas geradas no Edge Impulse Studio.
- `firmware/`: reservado para a próxima etapa com a biblioteca C/C++ exportada, rotina de interrupção (ISR) do sensor IR, critério de descarte ($c_{\text{defeito}} \ge 0{,}80$) e medições reais no ESP32-S3 físico.

Consulte [plan.md](plan.md) para acompanhar o cronograma das próximas etapas (comparação com FOMO, medição em bancada no ESP32-S3 e validação física na esteira).
