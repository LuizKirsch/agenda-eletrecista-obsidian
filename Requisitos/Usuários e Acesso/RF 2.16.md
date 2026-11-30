---
tags: [requisito]
id: "RF 2.16"
modulo: "[[Usuários e Acesso]]"
prioridade: Média
alterado: false
entrega: 3
implementacao: pendente
---
# RF 2.16

o sistema deve permitir que qualquer usuário, inclusive na tela de login, alterne entre o tema claro e o escuro por um botão na barra de navegação; a escolha vale para todas as telas, fica salva no aparelho em que foi feita e, sem escolha salva, o sistema segue o tema do aparelho (decisão do projeto);

**Módulo:** [[Usuários e Acesso]]
**Entidades:** —
**Implementação:** pendente. Botão de alternar em `client/src/pages/Layout.jsx` (menu lateral no computador e menu da conta no celular, junto do seletor de [[RF 2.15]]) e também em `client/src/pages/Login.jsx`. Escolha guardada no `localStorage` (`tema`: `claro`/`escuro`), nunca no servidor, no mesmo padrão do `fonte.js`.
**Regras:** —

## Contexto e objetivo
Quem usa o sistema à noite ou em ambiente escuro (eletricista em campo) pede uma opção de cores escuras. O objetivo é oferecer o tema escuro sem mudar layout nem comportamento das telas.

## Regras
1. Disponível para todos os perfis (secretária e eletricista) e também antes do login.
2. A escolha fica salva no aparelho (`localStorage`), não no cadastro do usuário, pelo mesmo motivo da [[RF 2.15]]: a pessoa pode querer escuro no celular e claro no computador.
3. Padrão (decisão do projeto): sem escolha salva, segue `prefers-color-scheme` do aparelho; se o aparelho não informar, usa o tema claro. Depois que o usuário clica no botão, vale a escolha salva.
4. O tema é aplicado antes de a página aparecer (script no `index.html`, antes do React), sem piscar a cor errada ao abrir ou recarregar.
5. Contraste mínimo WCAG AA nos dois temas: 4,5:1 para texto normal e 3:1 para texto grande e componentes (bordas de campo, ícones, foco).
6. A impressão da OS sai sempre no tema claro.

## Critérios de aceite
1. O botão de alternar aparece na navbar para secretária e eletricista, no computador e no celular.
2. O botão aparece na tela de Login.
3. Um clique troca o tema na hora, em todas as telas, sem recarregar.
4. Ao recarregar ou reabrir o navegador, o tema escolhido continua aplicado.
5. Sair do sistema (logout) não apaga a escolha do tema.
6. Em outro aparelho/navegador, a escolha não é levada junto.
7. Sem escolha salva e com o aparelho em modo escuro, o sistema abre escuro; com o aparelho em claro ou sem preferência, abre claro.
8. Ao abrir ou recarregar no tema escuro, não aparece fundo branco antes do tema.
9. Textos, campos, botões, eventos da agenda e mensagens de erro atingem contraste WCAG AA nos dois temas.
10. O botão tem nome acessível (ex.: "Ativar tema escuro"/"Ativar tema claro") e funciona pelo teclado.
11. A impressão da OS sai no tema claro mesmo com o escuro ativo.
12. O tema escuro funciona junto com qualquer tamanho de letra da [[RF 2.15]].

## Pendências
- Confirmar com o Luiz o padrão da regra 3 (seguir o aparelho) ou se deve ser sempre claro. Responsável: Luiz.
- Paleta do tema escuro e cores dos eventos da agenda por situação. Responsável: UX.
- A Visão Geral não lista funcionalidades de acessibilidade/aparência; avaliar se entra lá. Responsável: Luiz.

> Origem: Task #9 (modo escuro na navbar), 27/11/2026.

Voltar: [[00 - Visão Geral]]
