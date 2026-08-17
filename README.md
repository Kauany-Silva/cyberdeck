# CYBERDECK - Raposa virtual

Um pequeno dispositivo eletrônico portátil com uma raposa virtual animada, desenvolvido como um projeto de programação, eletrônica e animação.

A ideia é criar uma espécie de "pet virtual" simples, inspirado em dispositivos como Tamagotchi e Pou, mas com uma proposta minimalista: uma pequena tela exibindo uma raposinha que possui diferentes expressões, comportamentos, animações e eventos especiais.

O projeto foi pensado para funcionar tanto sobre uma mesa/estante quanto como um pequeno chaveiro.

---

## Sobre o projeto 

A raposa permanece na tela realizando pequenas animações e mudando de expressão de forma aleatória.

Ela poderá:

- Demonstrar diferentes emoções;
- Piscar e realizar pequenas animações;
- Dormir quando estiver no escuro;
- Acordar quando houver luz;
- Reagir ao toque;
- Possuir um modo surpresa;
- Possuir um modo ignorado;
- Comemorar datas especiais (Natal, páscoa, etc);
- Reconhecer aniversários programados;
- Receber outros pequenos personagens em eventos especiais;
- Apresentar eventos aleatórios e raros.

A intenção não é criar um jogo completo, mas sim um pequeno dispositivo que pareça ter uma "personalidade"

## Objetivos 
- Aprender mais sobre programação embarcada;
- Trabalhar com ESP32;
- Aprender a controlar uma tela pequena;
- Trabalhar com animações quadro a quadro;
- Aprender conceitos básicos de eletrônica;
- Criar um projeto físico integrado com software;
- Desenvolver um projeto autoral para presentear uma amiga.

---

## Tecnologias e componentes

### Hardware

- ESP32 Super Mini;
- Tela LCD/OLED de aproximadamente 5 x 5 cm;
- Bateria recarregável de aproximadamente 800mAh;
- Sensor de luminosidade;
- Sensor de toque (se necessário)
- Componentes para carregamento e alimentação;
- Estrutura/carcaça personalizada.

### Software
- C++;
- Arduino IDE;
- Git;
- GitHub.

## Animações

As anima~ções são feitas como **frames completos**.

Em vez de separar o corpo, cauda, olhos e orelhas em imagens diferentes, cada frame contém a raposinha inteira.

Exemplo:

```text
frame_01 -> posição inicial
frame_02 -> cauda começa a se mover
frame_03 -> cauda para o outro lado
frame_04 -> piscando
frame_05 -> olhos abertos
