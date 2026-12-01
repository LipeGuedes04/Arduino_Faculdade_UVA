# Comunicação Serial entre Dois Arduinos (Transmissor e Receptor)

> **Trabalho Acadêmico:** Projeto desenvolvido para a disciplina de **[Nome da Disciplina]** do curso de **[Nome do Curso]** na **Universidade Veiga de Almeida (UVA)**.

## Sobre o Projeto

Este projeto demonstra a comunicação serial assíncrona (**UART** via pinos `TX` e `RX`) entre duas placas **Arduino Uno**, simulada na plataforma **Tinkercad**. 

O sistema funciona na arquitetura transmissor-receptor: ao pressionar um botão conectado ao primeiro Arduino, um sinal digital é enviado via porta Serial para o segundo Arduino, que interpreta o dado e aciona simultaneamente dois LEDs (vermelho e amarelo).

## Circuito

![Diagrama do Circuito no Tinkercad](circuito.png)

## Componentes Utilizados

* 2x Arduino Uno R3
* 1x Pushbutton (Botão)
* 2x LEDs (1 Vermelho e 1 Amarelo)
* 2x Resistores (220Ω / 330Ω)
* Jumpers para conexões de alimentação (`GND`), sinais e comunicação cruzada (`TX -> RX` e `RX -> TX`)
