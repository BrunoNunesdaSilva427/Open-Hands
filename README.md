# Open Hands

Sistema web de gestão para **ONGs e igrejas católicas e evangélicas**. Várias organizações podem se cadastrar, e cada uma gerencia apenas os seus próprios dados, que ficam **criptografados** com a senha da organização. O sistema cobre ação social (assistidos, doações, entregas, estoque e voluntários) e, no caso das igrejas, agenda de celebrações, membros, dízimos e ofertas, livro de registros, grupos, patrimônio e intenções ou pedidos de oração, sempre com relatórios de prestação de contas.

**Demonstração:** `https://brunonunesdasilva427.github.io/open-hands/` (troque pelo endereço do seu GitHub Pages)

> Projeto desenvolvido como Projeto de Extensão do curso de Ciência da Computação (Unopar/Anhanguera), no Programa de Contexto à Comunidade. O cenário é uma simulação: organizações, nomes e números usados nos exemplos são fictícios.

## Funcionalidades

### Para todas as organizações

- **Várias organizações no mesmo sistema**, cada uma com tipo próprio (ONG, igreja católica ou igreja evangélica) e senha própria. Rótulos e módulos se adaptam ao tipo escolhido.
- **Assistidos:** cadastro, edição, busca, prioridade (normal, alta ou urgente), consentimento LGPD obrigatório e aviso de possível duplicidade (mesmo documento, ou mesmo nome e telefone).
- **Inativar, reativar e anonimizar:** assistidos com entregas não são excluídos. A anonimização apaga os dados pessoais e preserva o histórico estatístico.
- **Histórico por assistido:** lista de entregas, data da última, alerta de mais de 30 dias sem atendimento e aviso de entrega repetida no mesmo mês.
- **Itens padronizados:** cadastro com unidade (un, kg, cesta, litro ou caixa) e estoque mínimo.
- **Doações:** registro por data, doador, item, quantidade e validade, com alerta de vencimento em até 30 dias e **recibo para impressão ou PDF**.
- **Entregas:** vinculadas a um assistido e a um item, com o campo "recebido por". O sistema **bloqueia a entrega quando o saldo é insuficiente**.
- **Estoque por item:** saldo calculado automaticamente, com destaque em vermelho para itens abaixo do mínimo ou negativos.
- **Voluntários:** cadastro com função e disponibilidade (agentes de pastoral ou obreiros, nas igrejas).
- **Agenda:** compromissos com data, hora, tipo, local, responsável, equipe escalada e situação (agendado, realizado ou cancelado).
  - Católica: missa, procissão, novena, terço, confissão, adoração, batizado, casamento, primeira eucaristia, crisma, catequese e festa do padroeiro.
  - Evangélica: culto, escola bíblica, célula, vigília, batismo, santa ceia, casamento, conferência e ensaio.
  - ONG: reunião, evento, mutirão e distribuição.
- **Painel:** indicadores, próximos compromissos, estoque, validades próximas, gráfico de doações x entregas dos últimos seis meses e maiores doadores.
- **Relatório por período:** cabeçalho da organização, indicadores, perfil dos atendidos por faixa etária e bairro, compromissos realizados, linha de assinatura do responsável e impressão ou PDF.
- **Filtros e exportação:** busca (inclusive pelo nome do item), filtro por período e exportação CSV de cada lista e do relatório.
- **Backup criptografado:** exportar e importar uma organização ou **todas de uma vez**, com lembrete quando o último backup tiver 15 dias ou mais.

### Módulos exclusivos das igrejas

- **Membros:** situação (membro, visitante, em formação ou afastado), grupo ou ministério, data de entrada, consentimento LGPD e **aniversariantes do mês** no painel.
- **Dízimos e ofertas:** dízimo, oferta, coleta, campanha e despesa, com saldo mensal no painel, totais no relatório e recibo imprimível.
- **Intenções de missa** (católica) ou **pedidos de oração** (evangélica), ligados a uma celebração da agenda.
- **Livro de registros:** "Sacramentos" na católica e "Batismos e casamentos" na evangélica, com celebrante, padrinhos ou testemunhas, livro, folha e número.
- **Grupos e pastorais** e **patrimônio** (bens, local, estado e valor estimado).

> O livro de registros do sistema é um controle de consulta e não substitui os livros oficiais da igreja.

## Tecnologias

- HTML, CSS e JavaScript puro, em um único arquivo `index.html`, sem dependências nem etapa de build.
- Armazenamento no `localStorage` do navegador, sempre com dados cifrados.
- Web Crypto API: AES-256-GCM para os dados e PBKDF2 (SHA-256, 250 mil iterações) para derivar a chave a partir da senha.
- Interface em estilo Metro UI (tiles planos e coloridos), responsiva, com fundo branco.
- Hospedagem estática no GitHub Pages.

## Como publicar no GitHub Pages

1. Crie um repositório (por exemplo, `open-hands`) e envie o `index.html`.
2. Em **Settings → Pages**, escolha a branch principal e a pasta raiz (`/root`).
3. Aguarde alguns minutos e acesse `https://seu-usuario.github.io/open-hands/`.

Para testar localmente, basta abrir o `index.html` no navegador.

## Como usar

1. Na tela inicial, clique em **Cadastrar organização** e defina o tipo (ONG, igreja católica ou igreja evangélica), nome, cidade, responsável e uma senha de pelo menos 6 caracteres.
2. Entre pelo tile correspondente e informe a senha.
3. Cadastre os itens, depois assistidos (e, nas igrejas, membros), registre doações, entregas, compromissos na agenda e demais registros.
4. Acompanhe estoque, validades, próximos compromissos e indicadores no painel.
5. Em **Relatório**, escolha o período, imprima ou exporte em CSV.
6. Em **Ajustes**, exporte o backup com frequência.

## Estrutura de dados

Cada organização é guardada como um registro cifrado. Ficam em claro apenas os campos necessários para montar a tela inicial.

```text
Organização { id, nome, cidade, tipo, salt, iv, ct (dados cifrados), bk (último backup) }
```

Dentro dos dados cifrados:

```text
resp          responsável pela organização
Item          { id, nome, un, min }
Assistido     { id, nome, doc, tel, nasc, membros, bairro, end, prio, obs, lgpd, ativo }
Doação        { id, data, doador, item, qtd, val }
Entrega       { id, data, fam, item, qtd, rec }
Voluntário    { id, nome, tel, func, disp }
Agenda        { id, data, hora, tipo, desc, local, resp, equipe, st }
Membro        { id, nome, tel, nasc, grupo, desde, sit, lgpd }
Finança       { id, data, tipo, valor, pessoa, obs }
Intenção      { id, data, nome, texto, cel }
Registro      { id, data, tipo, nome, cel, test, liv, obs, lgpd }
Grupo         { id, nome, coord, tel, dia, obs }
Bem           { id, nome, qtd, local, est, val, obs }
```

## Segurança e privacidade

- Os dados são criptografados com **AES-256-GCM**. A chave é derivada da senha com PBKDF2 e **nunca é armazenada**: a senha correta é reconhecida porque a decifragem funciona.
- Cada organização tem sal próprio. A chave existe só na memória durante a sessão, e o acesso é encerrado ao recarregar a página.
- O **backup `.json` já sai criptografado**: só abre com a senha da organização.
- Todo texto digitado é escapado antes de ser exibido (prevenção de XSS).
- A exportação CSV neutraliza células que começam com `=`, `+`, `-` ou `@` (injeção de fórmulas).
- A importação de backup valida o formato e pede confirmação antes de substituir uma organização existente.
- **LGPD:** o consentimento é obrigatório no cadastro de assistidos, membros e registros. Não registre a religião ou a crença dos assistidos, que são dados sensíveis. Cadastre apenas o necessário.

**Limitações importantes**

- Os dados ficam **somente no navegador do aparelho** e não são sincronizados entre aparelhos. Limpar os dados do navegador apaga tudo, por isso faça backups. Para levar uma organização a outro aparelho, use o backup.
- **Se a senha for esquecida, os dados não podem ser recuperados**, pois a senha é a chave. Guarde-a com o responsável da organização.
- Todos que usam a organização compartilham a mesma senha e enxergam todos os módulos, inclusive dízimos.
- A criptografia protege os dados em repouso no aparelho, mas não substitui os cuidados de acesso ao computador.

## Próximos passos

- Sincronização entre aparelhos com banco online (Firebase ou Supabase), mantendo a criptografia no navegador para que só texto cifrado fique na nuvem.
- Perfis de acesso (administrador, tesoureiro, secretário e voluntário), com senhas distintas.
- Importação de planilhas CSV de assistidos e doações.
- Repetição automática de compromissos semanais, como a missa dominical.
- Controle de horas dos voluntários, lista de espera e assinatura na tela no comprovante de entrega.
- PWA, com funcionamento offline e instalação no celular.
- Política de privacidade completa e termo de consentimento impresso.

## Autor

**Bruno Nunes da Silva** - Ciência da Computação, Unopar/Anhanguera.

## Licença

Defina a licença do repositório (por exemplo, MIT) e adicione o arquivo `LICENSE`.
