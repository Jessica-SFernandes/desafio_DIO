# 🦸 Classificador de Nível de Herói

Este projeto foi desenvolvido como parte de um **desafio de lógica de programação**, com o objetivo de praticar conceitos fundamentais da programação utilizando **JavaScript**.

---

## 🎯 Objetivo do Desafio

Criar um programa que:

- Armazene o **nome** de um herói
- Armazene a quantidade de **experiência (XP)**
- Utilize **estruturas de decisão** para classificar o nível do herói
- Exiba uma mensagem final com o nome e o nível alcançado

---

## 🧠 Conceitos Utilizados

- Variáveis
- Operadores lógicos
- Estruturas condicionais (`if`, `else if`, `else`)
- Template Strings

---

## 🏆 Classificação de Níveis

| XP do Herói            | Nível       |
|------------------------|-------------|
| Menor que 1.000        | Ferro       |
| 1.001 a 2.000          | Bronze      |
| 2.001 a 5.000          | Prata       |
| 5.001 a 7.000          | Ouro        |
| 7.001 a 8.000          | Platina    |
| 8.001 a 9.000          | Ascendente  |
| 9.001 a 10.000         | Imortal    |
| Maior ou igual a 10.001| Radiante   |

---

## 💻 Código de Exemplo

```javascript
let nomeHeroi = "Artemis";
let xp = 8500;
let nivel = "";

if (xp < 1000) {
  nivel = "Ferro";
} else if (xp <= 2000) {
  nivel = "Bronze";
} else if (xp <= 5000) {
  nivel = "Prata";
} else if (xp <= 7000) {
  nivel = "Ouro";
} else if (xp <= 8000) {
  nivel = "Platina";
} else i
