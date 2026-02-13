# 📘 README – Sistema de Portaria (Condicionais em JavaScript)

## 📌 Sobre o Projeto

Este projeto consiste em um **Sistema de Portaria** desenvolvido para praticar **estruturas condicionais em JavaScript**.

O sistema simula o controle de acesso de uma empresa chamada **TechZone**, permitindo a entrada apenas de usuários cadastrados e dentro do horário permitido.

---

## 🎯 Objetivo da Atividade

* Trabalhar lógica condicional (`if`, `else if`, `else`)
* Utilizar operadores lógicos (`&&`, `!`)
* Manipular elementos do DOM
* Validar informações digitadas pelo usuário
* Compreender como o JavaScript toma decisões

---

## 🛠 Tecnologias Utilizadas

* HTML5
* JavaScript
* Manipulação do DOM

---

## ⚙️ Como o Sistema Funciona

O sistema possui:

* Um campo para digitar o **nome**
* Um campo para digitar a **hora (0–23)**
* Um botão para verificar o acesso
* Uma área de mensagem para exibir o resultado

---

## 🧠 Lógica Aplicada

Dentro da função `verificar()`, o sistema:

1. Cria uma lista de usuários autorizados:

```javascript
let autorizados = ["Ana", "Mariana", "Isabela", "João","Nicoly"];
```

2. Captura os valores digitados pelo usuário:

```javascript
let nome = document.getElementById("nome").value;
let hora = Number(document.getElementById("hora").value);
```

3. Verifica as condições:

### ✅ Regra 1 – Acesso Permitido

Se o nome estiver na lista **E** a hora for menor que 22:

```javascript
if (autorizados.includes(nome) && hora < 22)
```

Mensagem exibida:

> Acesso Permitido!

---

### ❌ Regra 2 – Usuário Não Cadastrado

Se o nome não estiver na lista:

```javascript
else if (!autorizados.includes(nome))
```

Mensagem exibida:

> Usuário não cadastrado.

---

### ⏰ Regra 3 – Fora do Horário

Se estiver autorizado, mas após as 22h:

```javascript
else
```

Mensagem exibida:

> Fora do horário permitido.

---

## 📚 Conceitos Trabalhados

✔ Estruturas condicionais
✔ Operadores lógicos (`&&` e `!`)
✔ Método `.includes()` para verificar existência em array
✔ Conversão de string para número com `Number()`
✔ Manipulação de texto e estilo via JavaScript

---

## ⚠️ Pontos de Atenção

Durante os testes, foi possível observar a importância de:

* Validar se os campos estão vazios
* Garantir que a hora esteja entre 0 e 23
* Entender que `Number("")` retorna `0`
* Compreender que comparações com `NaN` retornam `false`

Esses detalhes são fundamentais para evitar comportamentos inesperados no sistema.

---

## 🚀 Aprendizado

Com essa atividade foi possível entender que:

A programação permite criar sistemas que tomam decisões com base em regras definidas.
Pequenos detalhes na validação podem impactar completamente o funcionamento da lógica.

Este exercício representa um avanço no estudo de **condicionais em JavaScript**, preparando para conteúdos futuros como:

* Validação de formulários
* Sistemas de login
* Estruturas de repetição
* Projetos interativos mais completos

---

## 🏁 Conclusão

O Sistema de Portaria TechZone é uma prática essencial para desenvolver raciocínio lógico e compreensão da tomada de decisão em programação.

Ele demonstra como o JavaScript pode controlar acesso com base em regras simples, simulando situações reais do dia a dia.

---
