### Registro da Semana 12
# 🦆 O Pato de Borracha e o Mistério dos Re-renders

> *"Toda grande performance começa com uma pergunta honesta ao pato."*
> — Nenhum desenvolvedor famoso, mas devia ser.

---

## Introdução

Imagine a cena: você acabou de abrir seu app React no navegador. Clicou em um botão inocente. E lá no console, você vê aquela mensagem surgir **dezenas de vezes**, como se o componente tivesse bebido cinco cafés e decidido trabalhar em overdrive.

A performance do seu app está sumindo na sua frente. O culpado? **Re-renders desnecessários.**

Mas calma. Antes de sair refatorando tudo no desespero, vamos convocar o melhor consultor de debugging que já existiu: **🦆 O Pato de Borracha**.

Ele não vai te dar a resposta. Ele vai te ouvir enquanto *você mesmo* chega nela.

---

## 1. O Cenário Problema — O Código

Abaixo está um app simples. Parece inofensivo. Parece até fofo. Mas tem um problema escondido que vai custar caro quando a lista crescer.

Leia com atenção antes de continuar:

```jsx
// App.jsx
import { useState } from "react";

// ─── Componente Filho: Lista "Pesada" ───────────────────────────────────────
function ListaProdutos({ produtos }) {
  console.log("Ih, renderizei de novo! 🦆");

  return (
    <ul>
      {produtos.map((p) => (
        <li key={p.id}>
          {p.nome} — R$ {p.preco.toFixed(2)}
        </li>
      ))}
    </ul>
  );
}

// ─── Componente Pai: Painel de Controle ─────────────────────────────────────
export default function App() {
  const [busca, setBusca] = useState("");

  const produtos = [
    { id: 1, nome: "Teclado Mecânico", preco: 349.9 },
    { id: 2, nome: "Mouse Gamer", preco: 189.5 },
    { id: 3, nome: "Monitor 4K", preco: 2199.0 },
    { id: 4, nome: "Headset RGB", preco: 279.0 },
    { id: 5, nome: "Webcam HD", preco: 159.9 },
  ];

  return (
    <div>
      <h1>Painel de Produtos</h1>

      <input
        type="text"
        placeholder="Buscar algo..."
        value={busca}
        onChange={(e) => setBusca(e.target.value)}
      />

      <p>Você digitou: {busca}</p>

      <ListaProdutos produtos={produtos} />
    </div>
  );
}
```

> **Instrução:** Abra esse código no seu ambiente (pode usar o [StackBlitz](https://stackblitz.com/) ou o seu VS Code), rode o app e observe o console **enquanto digita** no campo de busca.

---

## 2. A Missão — Conversando com o Pato 🦆

### O que é Rubber Duck Debugging?

**Rubber Duck Debugging** (ou *Depuração com o Pato de Borracha*) é uma técnica real, usada por desenvolvedores profissionais do mundo inteiro. A ideia é simples:

1. Você pega um pato de borracha (ou qualquer objeto inanimado — um caneco, uma planta, seu gato indiferente).
2. Você **explica o seu código em voz alta**, linha por linha, como se o pato nunca tivesse visto JavaScript na vida.
3. No processo de explicar, **seu cérebro conecta os pontos** e você mesmo acha o problema — antes mesmo de terminar a explicação.

O pato não sabe nada. Mas você sabe mais do que imagina. Ele só te dá a audiência que você precisa.

---

### Roteiro de Perguntas para o seu Pato

Pegue o pato (físico ou imaginário), responda cada pergunta **em voz alta ou por escrito**, e não pule etapas.

---

**Pergunta 1 — Entendendo o fluxo:**

> *"Pato, o que acontece no componente `App` toda vez que eu digito uma letra no campo de busca? O estado muda? Qual estado?"*

Pense: o que `setBusca` provoca no React? O que o React faz quando um estado muda?

---

**Pergunta 2 — Rastreando o impacto:**

> *"Pato, quando o componente `App` re-renderiza, o que acontece com os componentes filhos que estão dentro dele?"*

Por padrão, o React re-renderiza um componente filho quando... o quê? Somente quando as props mudam, ou sempre que o pai re-renderiza?

---

**Pergunta 3 — Analisando as props:**

> *"Pato, as props que chegam em `ListaProdutos` mudaram entre um keystroke e outro? O array `produtos` é diferente a cada render? Por quê?"*

Olhe onde `produtos` é declarado dentro de `App`. Onde ele vive? O que acontece com ele a cada re-render do pai?

---

**Pergunta 4 — Concluindo a investigação:**

> *"Pato, então... `ListaProdutos` está recebendo exatamente os mesmos dados a cada re-render do pai, mas mesmo assim executa de novo. Existe alguma forma de dizer pro React: 'ei, as props não mudaram, não precisa trabalhar de novo'?"*

Se você chegou até aqui e tem uma resposta na ponta da língua, o pato está orgulhoso. 🦆✨

---

## 3. Sua Missão — Encontre a Solução

Com base nas respostas que você deu ao pato, agora é hora de pesquisar e corrigir o problema.

**O que você deve buscar:** existe uma ferramenta nativa do React projetada exatamente para esse cenário — impedir que um componente filho re-renderize quando as props que ele recebe não mudaram. Pesquise na [documentação oficial do React](https://react.dev/) ou no Google por termos como:

- *"evitar re-renders desnecessários React"*
- *"memoização de componentes React"*
- *"otimização de performance React componente filho"*

> **Critério de sucesso:** ao digitar no input, a mensagem `"Ih, renderizei de novo! 🦆"` deve aparecer **apenas uma vez** — na montagem inicial do componente — e não mais a cada tecla pressionada.

---

## 4. Desafio Extra (Opcional) 🏆

Achou e aplicou a solução? Ótimo. O pato está sorrindo.

Mas aí surge um novo requisito: você precisa passar uma **função** como prop para `ListaProdutos` — por exemplo, um callback `onSelecionarProduto`.

```jsx
<ListaProdutos
  produtos={produtos}
  onSelecionarProduto={(id) => console.log("Selecionado:", id)}
/>
```

**Pergunta para o pato:**

> *"Pato, funções declaradas inline dentro do JSX são recriadas a cada render do pai. A solução que encontrei vai continuar funcionando? O guarda-costas ainda vai segurar o re-render?"*

Pense nisso. Teste. E quando o console começar a imprimir de novo...

💡 **Dica:** pesquise sobre o hook `useCallback`. Ele é o parceiro inseparável da solução que você encontrou quando funções estão envolvidas na jogada.

O pato vai continuar sorrindo — mas só se você fizer sua parte. 🦆

---

## Resumo da Atividade

| Conceito | O que investigamos |
|---|---|
| **Re-render padrão do React** | Componentes filhos re-renderizam quando o pai re-renderiza, mesmo sem mudança nas props |
| **Rubber Duck Debugging** | Explicar o código em voz alta para um "ouvinte" revela problemas que a leitura silenciosa esconde |
| **Memoização de componentes** | Sua pesquisa revelará a ferramenta certa — e por que ela existe |
| **Referencial vs. Valor** | Arrays e funções criados inline são "novos" a cada render — um detalhe importante para a solução funcionar de verdade |
| **`useCallback`** | Próximo passo: estabilizar referências de funções passadas como props |

---

*Bons estudos — e lembre-se: o pato está sempre disponível, custa zero reais e nunca vai te julgar pelo seu código. 🦆*
