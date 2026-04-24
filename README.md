# 📱 Sistema de Pedido e Replay para Estádios

## 👥 Integrantes

* Arthur Kyldare

---

## 🎯 Problema Focado

O projeto busca resolver duas dores principais do torcedor dentro de um estádio:

* **Filas longas para comprar comida e bebida**, fazendo o usuário perder momentos importantes do jogo
* **Dificuldade em rever lances importantes (replays)** durante a partida

A solução propõe um sistema mobile onde o torcedor pode:

* Pedir lanches diretamente pelo celular
* Acompanhar o status do pedido
* Assistir replays dos lances do jogo em tempo real

---

## 💡 Justificativa de Design

A interface foi organizada com foco em **rapidez, simplicidade e fluxo intuitivo**, considerando que o usuário estará em um ambiente movimentado (estádio).

Principais decisões:

* **Busca inicial (“Qual jogo você está?”)**
  → Facilita a identificação rápida do evento

* **Lista de locais (ex: Estádio X)**
  → Permite selecionar rapidamente o contexto

* **Tela de escolha (“O que procura?”)**
  → Direciona o usuário para duas ações principais: comida ou conteúdo

* **Tela de restaurante / lanches**
  → Layout simples com opções diretas para evitar distrações

* **Status do pedido (PRONTO)**
  → Feedback claro e rápido sobre o andamento

* **Tela de replay (“Lances do dia”)**
  → Conteúdo organizado por tipo (ex: partida) com miniaturas clicáveis

* **Leitor QR Code**
  → Facilita retirada do pedido sem filas ou confusão

Tudo foi pensado para minimizar cliques e tempo de decisão.

---

## 🔄 Fluxo do Usuário

### 🍔 Pedir um lanche

1. Usuário abre o app
2. Digita ou seleciona o jogo (“Qual jogo você está?”)
3. Escolhe o local (ex: Estádio X)
4. Seleciona a opção de comida (“O que procura?”)
5. Acessa o restaurante
6. Escolhe os itens do menu
7. Realiza o pedido
8. Acompanha o status (ex: “PRONTO”)
9. Vai até o local e utiliza o **QR Code** para retirada

---

### 🎥 Ver um replay

1. Usuário abre o app
2. Seleciona o jogo
3. Escolhe a opção de conteúdo/replay
4. Acessa a tela “Lances do Dia”
5. Filtra por tipo (ex: “Partida”)
6. Seleciona o lance desejado
7. Assiste ao replay diretamente no app

---

## 📎 Observações

O sistema foi pensado para:

* Melhorar a experiência do torcedor
* Reduzir filas físicas
* Manter o usuário engajado com o jogo mesmo fora do campo

---

✍️ Desenvolvido por Arthur Kyldare
