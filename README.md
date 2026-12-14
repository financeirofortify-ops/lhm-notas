# LHM · Notas de compra

Página do comprador do Loving Hut: entra com o e-mail e a senha que o administrador criou, manda a nota de compra
(fotos, valor, data, fornecedor), acompanha as notas dos últimos 30 dias e vê o resumo dos painéis de vendas e compras.

- Publicada pelo GitHub Pages (só arquivos estáticos).
- Os dados ficam no Supabase do LHM, protegidos pelas regras de acesso do banco (RLS): cada pessoa só cria e vê as
  próprias notas, não altera valores e só exclui a nota enquanto o financeiro não conferiu (depois, só ele). A chave em `config.js` é a publicável do Supabase (feita para ficar na
  página); ela não dá acesso a nada além do que essas regras deixam.
- O sistema financeiro do restaurante puxa as notas, confere a foto e devolve a situação de cada uma.
