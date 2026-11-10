# Requisitos não funcionais

Requisitos não funcionais descrevem **como o sistema deve ser**: seguro, rápido, fácil de usar, fácil de manter. Esta página junta os requisitos dos dois READMEs (API e interface).

- **Origem:** `API RNFxx` (README do `clinica-backend`) e `INT RNFxx` (README do `clinica-frontend`).
- **Status:** conferido no código das versões API v1.13.0 e interface v1.10.2.

---

| ID | Categoria | Requisito | Origem | Status |
|---|---|---|---|---|
| RNF01 | Segurança | Senhas guardadas com hash bcrypt; sessão por token JWT com prazo de expiração; cada rota liberada só para os perfis certos. | API RNF01, INT RNF04 | Implementado |
| RNF02 | Privacidade | Cada perfil acessa somente os dados que lhe dizem respeito, conforme a LGPD (Lei nº 13.709/2018). | API RNF02 | Implementado |
| RNF03 | Pagamentos | Dados de cartão e de pagamento não passam nem ficam guardados no servidor da clínica; são digitados em um componente do Stripe. | API RNF03, INT RNF04 | Implementado |
| RNF04 | Interoperabilidade | Comunicação em JSON sobre HTTPS, no estilo REST. | API RNF04 | Implementado |
| RNF05 | Disponibilidade | API publicada em nuvem (Render), banco gerenciado (MongoDB Atlas) e site publicado na Vercel. | API RNF05 | Implementado |
| RNF06 | Manutenibilidade | API organizada em camadas (rotas, controladores, serviços e modelos); interface em TypeScript, com rotas por arquivo e componentes reutilizáveis. | API RNF06, INT RNF06 | Implementado |
| RNF07 | Qualidade | Testes automatizados de integração cobrindo os fluxos principais. | API RNF07 | Parcial |
| RNF08 | Rastreabilidade | Alterações das consultas registradas com data e descrição. | API RNF08 | Implementado |
| RNF09 | Usabilidade | Fluxos curtos, linguagem simples e mensagens que explicam o motivo de cada bloqueio. | INT RNF01 | Implementado |
| RNF10 | Acessibilidade | Componentes com semântica e atributos ARIA, navegação por teclado e bom contraste, tendo como referência as WCAG 2.1. | INT RNF02 | Parcial |
| RNF11 | Responsividade | Menu lateral no computador e barra inferior no celular; layout adaptado a celular, tablet e computador. | INT RNF03 | Implementado |
| RNF12 | Desempenho | Carregamento por rota e atualização dos dados sem recarregar a página. | INT RNF05 | Implementado |

---

## Observações

**RNF01 (Segurança).** O token de sessão vale, por padrão, 8 horas. Depois disso, a pessoa precisa entrar de novo. Detalhes em [Segurança e privacidade](Seguranca-e-Privacidade).

**RNF05 (Disponibilidade).** A API usa o plano gratuito do Render, que desliga o servidor depois de um tempo sem uso. O primeiro acesso depois disso demora um pouco mais. As rotinas automáticas (encerramento, aviso perto da consulta e lista de espera) rodam enquanto a API está no ar; a lista de consultas também força o encerramento das consultas vencidas sempre que é carregada.

**RNF07 (Qualidade).** A API tem testes de integração (`node:test` e Supertest) com banco de teste separado e serviços externos simulados. A interface ainda não tem testes automatizados; eles aparecem como trabalho futuro no README da interface. A interface usa verificação de tipos (TypeScript), ESLint e Prettier.

**RNF10 (Acessibilidade).** A interface usa componentes Radix UI, com suporte a teclado e leitores de tela. A auditoria completa (WCAG 2.1 AA) e o ajuste do tamanho da letra pelo próprio usuário estão listados como trabalhos futuros.

---

## Diretrizes de experiência do usuário

Do README da interface, seção 9:

| Diretriz | Como aparece no sistema |
|---|---|
| Clareza | Uma ação principal por tela e linguagem direta, sem jargões técnicos |
| Prevenção de erros | Opções indisponíveis não aparecem e ações destrutivas pedem confirmação |
| Feedback | Mensagens de sucesso, erro e carregamento em cada ação |
| Legibilidade | Letras legíveis, botões grandes e bom contraste |
| Acessibilidade | Suporte a teclado e leitores de tela |
| Responsividade | Layout adaptado a celular, tablet e computador |
| Consistência | Mesmos padrões visuais e de navegação em todas as áreas |

Veja também: [Requisitos funcionais](Requisitos-Funcionais) · [Segurança e privacidade](Seguranca-e-Privacidade)
