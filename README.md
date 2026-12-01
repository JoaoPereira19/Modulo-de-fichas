# Módulo de Fichas — Ordem Paranormal

Sistema web para criar e gerenciar fichas de personagem de **Ordem Paranormal RPG**, feito para um grupo de amigos que joga junto.

O sistema calcula sozinho o que o livro manda calcular: PV, PE e Sanidade máximos, carga, Defesa e deslocamento. Assim o jogador só se preocupa com as escolhas do personagem.

> Projeto pessoal e de fã, sem fins lucrativos e sem afiliação oficial com Ordem Paranormal ou seus autores. As regras são implementadas com base no livro, sem reproduzir os textos oficiais.

---

## Por que este projeto existe

1. **Para o grupo:** ter as fichas num lugar só, com as contas feitas automaticamente e sempre de acordo com as regras.
2. **Para aprender:** o projeto também serve para estudar Vue e Nuxt na prática, construindo algo que vai ser usado de verdade.

O objetivo final, e o recurso mais esperado pelo grupo, é um **quadro investigativo compartilhado por campanha**.

---

## Estado atual

O projeto está em desenvolvimento ativo. A base de fichas já funciona; campanhas, login e o modo mestre ainda não existem.

### O que já funciona

- **Fichas:** listar, criar, ver, editar e excluir.
- **Dados da ficha:** nome, classe (Combatente, Especialista ou Ocultista), origem, trilha, NEX, atributos e recursos atuais.
- **Cálculos automáticos:**
  - PV, PE e Sanidade máximos, por classe e NEX (incluindo o patamar de NEX 99%).
  - Carga: limite, sobrecarga e excesso.
  - Defesa e deslocamento.
- **Prévia ao vivo:** ao criar ou editar uma ficha, os valores máximos se atualizam enquanto você digita.
- **Perícias:** as 28 perícias oficiais entram em toda ficha nova como *Leigo*, e o jogador altera o treino (Treinado, Veterano, Expert).
- **Rituais e inventário:** adicionar rituais e itens a partir do catálogo, e remover itens.
- **Catálogo oficial:** 26 origens, 28 perícias, 85 rituais (1º ao 4º círculo) e 77 itens.
- **Proteção contra erros:** dados inválidos são recusados com uma explicação em português, e registros duplicados ou inexistentes geram mensagens claras na tela.

### Ainda não implementado

- Habilidades (de origem, trilha, classe e poderes paranormais): já existem no banco, mas ainda sem tela.
- Login, campanhas e modo mestre.
- Bônus de proteções e escudos na Defesa.
- Perícias, rituais e itens customizados por campanha. As telas de criação existem em `/catalogo/*`, mas estão pausadas até existirem campanhas.

### Limitações conhecidas

- Sem login, qualquer pessoa com acesso ao sistema vê e edita todas as fichas.
- Rodar o seed mais de uma vez duplica rituais e itens.

---

## Roteiro

| Fase | Conteúdo | Situação |
|---|---|---|
| 1–2 | Fichas, catálogo oficial e cálculos automáticos | ✅ Concluída |
| — | Habilidades na ficha | 🔜 Próximo passo |
| 3 | Modo Mestre: login, campanhas, NPCs e catálogo customizado por campanha | Planejada |
| 4 | Rolagens de dados compartilhadas em tempo real | Planejada |
| 5 | Quadro investigativo compartilhado por campanha | Planejada |

---

## Tecnologias

| Parte | Tecnologia |
|---|---|
| Framework | [Nuxt 4](https://nuxt.com) (Vue 3) |
| Estado nas telas | [Pinia](https://pinia.vuejs.org) |
| Servidor / API | Nitro (embutido no Nuxt) |
| Banco de dados | MongoDB Atlas |
| ORM | [Prisma](https://www.prisma.io) 6.19 |
| Validação | [zod](https://zod.dev) |
| Testes | [Vitest](https://vitest.dev) |
| Gerenciador de pacotes | pnpm |

> ⚠️ **Não atualize o Prisma para a versão 7.** Ela não suporta MongoDB.

---

## Como rodar localmente

### Requisitos

- [Node.js](https://nodejs.org) em versão **LTS** (22.x). Versões "current" já quebraram dependências neste projeto.
- [pnpm](https://pnpm.io)
- Um cluster no [MongoDB Atlas](https://www.mongodb.com/atlas) (o plano gratuito serve), com o IP da sua máquina liberado em *Network Access*.

### Passo a passo

1. Instale as dependências:

   ```bash
   pnpm install
   ```

   Se aparecer um aviso de *builds* ignorados, rode `pnpm approve-builds` e aprove todos.

2. Crie um arquivo `.env` na raiz do projeto com a conexão do banco:

   ```env
   DATABASE_URL="mongodb+srv://USUARIO:SENHA@SEU-CLUSTER.mongodb.net/NOME_DO_BANCO?retryWrites=true&w=majority"
   ```

   - O **nome do banco** depois do `.net/` é obrigatório.
   - Se a senha tiver caracteres especiais, eles precisam estar codificados para URL.
   - **Nunca envie o `.env` para o GitHub**: ele contém a senha do banco. O arquivo já está no `.gitignore`.

3. Crie as coleções e popule o catálogo oficial:

   ```bash
   npx prisma generate
   npx prisma db push
   npx prisma db seed
   ```

4. Suba o servidor de desenvolvimento:

   ```bash
   pnpm run dev
   ```

   Depois, acesse [http://localhost:3000/fichas](http://localhost:3000/fichas).

### Outros comandos

| Comando | Para quê |
|---|---|
| `pnpm test` | Roda os testes das regras do jogo |
| `pnpm test:watch` | Roda os testes de novo a cada arquivo salvo |
| `npx prisma studio` | Abre os dados do banco no navegador |
| `npx prisma generate` | Regenera o cliente do Prisma depois de mudar o `schema.prisma` |

---

## Organização do código

```
app/                  # telas (Vue)
├── pages/fichas/     # listagem, nova ficha, ver e editar ficha
├── components/ficha/ # formulário da ficha e componentes de adicionar perícia/ritual/item
├── stores/           # estado compartilhado (Pinia)
└── utils/            # funções auxiliares das telas

server/               # API (Nitro)
├── api/              # rotas: /api/personagens, /api/rituais, /api/itens, ...
└── utils/            # Prisma, validação (zod), tratamento de erros

shared/utils/         # regras do jogo, usadas pelo servidor e pelas telas
tests/                # testes automáticos das regras
prisma/               # schema do banco e seed do catálogo oficial
```

Os detalhes de arquitetura, as decisões de design e os padrões para escrever rotas novas estão no [`CLAUDE.md`](CLAUDE.md).

---

## Regras implementadas

Os máximos de PV, PE e Sanidade seguem a tabela de classes do livro. A cada patamar de NEX (de 5 em 5% até 95%, e depois 99%), o personagem ganha:

| Classe | PV | PE | Sanidade |
|---|---|---|---|
| Combatente | 20 + Vigor, +4 + Vigor por NEX | 2 + Presença, +2 + Presença por NEX | 12, +3 por NEX |
| Especialista | 16 + Vigor, +3 + Vigor por NEX | 3 + Presença, +3 + Presença por NEX | 16, +4 por NEX |
| Ocultista | 12 + Vigor, +2 + Vigor por NEX | 4 + Presença, +4 + Presença por NEX | 20, +5 por NEX |

- **Carga:** limite de 5 × Força espaços (2 com Força 0). Acima do limite, o personagem fica sobrecarregado; acima do dobro, a carga é excedida.
- **Defesa:** 10 + Agilidade.
- **Deslocamento:** 9 m, ou 6 m quando sobrecarregado ou com a carga excedida.

Essas regras ficam em `shared/utils/calcularRecursos.ts` e são cobertas por testes automáticos.
