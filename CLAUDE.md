# CLAUDE.md · NovaPay Dev & QA

## A regra do dinheiro
Todo valor é um número inteiro de centavos ($10.59 = `1059`), nunca um float: no código, nos testes e nos dados.
Preço chega como texto (`"4.85"`): converta o texto em centavos primeiro, depois some inteiros. Nunca `int(preco * 100)`.
Por quê: float não guarda a maioria dos decimais exatos (`10.59` vira `10.5899999...`) e um centavo some: o bug $10.59 no recibo vs $10.58 no dashboard.

## Rodar, testar e publicar
Sempre a partir da raiz do repo.
- Rodar local: `novapay dev` → porta 3000 (se ocupada, usa a próxima livre e avisa qual; a 8080 é do HQ).
  Banco em memória, começa vazio toda vez; não toca na AWS. Cartão de teste: `4242 4242 4242 4242`.
- Testar: `python3 -m pytest app/tests`. Nesta máquina o pytest não vem instalado e `pip install --user` é bloqueado:
  use um venv (`python3 -m venv .venv && .venv/bin/pip install pytest && .venv/bin/python -m pytest app/tests`).
- Publicar: `novapay deploy` só depois do OK da pessoa e com os testes verdes (atualiza a função `novapay-api` e as páginas).
  Depois, `novapay status` mostra o endereço do app ao vivo.

## Regras do time (resumo do POLICY.md)
- Leia o `POLICY.md` antes de tudo, toda vez. Se um pedido quebra uma regra: pare, diga qual e pergunte à pessoa.
- Planeje e espere o OK: listar → explicar → propor (o que muda, como verificar, como desfazer) → esperar → fazer → verificar → registrar.
  Ler é sempre permitido; mudar AWS, o app ou a branch main nunca sem OK.
- Nunca mostre um segredo (senha, chave, token) na tela, em arquivo, commit, PR ou mensagem; só o nome. Achou um por acaso? Pare e avise onde está.
- Nenhuma correção sem um teste que falha antes (vermelho), depois verde.
- Trabalhe em uma branch e abra um pull request; mudanças pequenas, só o que o ticket pede.
- Só coisas da NovaPay (nome `novapay-` ou tag `project=novapay`), só na região da stack (`novapay status` mostra qual; aqui `us-east-2`). Na dúvida, não é nossa: pergunte.
- Não mexa na stack `novapay`, na função `novapay-platform`, em IAM (`NovaPayAgent`, `NovaPayBoundary`), billing ou orçamento de $50.
- Tags em tudo que criar: `project=novapay`, e `managed-by=hand` se feito fora de código.
- Só a pessoa digita (com `!`): `novapay reset`, `novapay destroy`, `novapay handover`. Nunca contorne um comando bloqueado pelo guard.
- Quem aprova: código do app e qualquer mudança que toca dinheiro (payments, refunds, payouts, ledger): Mei Chen.
  Infra legada/alarmes/on-call: Priya Raman. Infra como código/pipelines: Luis Ortega. Segurança/acesso/público: Sam Okafor.
  Custo mensal: Rachel Kim. Arquitetura: Dana Brooks. No bootcamp, quem dá o OK é a pessoa no teclado.
- "Access denied" em tudo: pare e avise a pessoa (pode ser o limite de $50); não procure outro caminho.
