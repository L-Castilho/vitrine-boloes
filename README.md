# Vitrine de Bolões — Terraço Loterias

Vitrine web que exibe os bolões Caixa disponíveis em uma lotérica física e leva o cliente
direto ao WhatsApp da loja com a mensagem já escrita. **A venda é sempre fechada por uma pessoa**:
o site não vende nem recebe pagamentos.

![Vitrine em modo tablet](docs/screenshot.png)

## Por que existe

A loja atualiza os bolões quase todo dia. Em vez de depender de atendimento para mostrar o que há
disponível, a vitrine fica acessível por QR code (e futuramente em tablets no balcão), e o atendente
só confirma a disponibilidade e envia o link oficial de compra da Caixa.

## Funcionalidades

- Cartões com jogo, descrição, data do sorteio, foto do recibo (dados pessoais já censurados) e preço total.
- Botão **"Quero esta cota"** que abre o WhatsApp com a mensagem pronta (jogo, sorteio e valor total).
- **Atualização pela planilha:** o dono edita uma Google Sheet e o site se atualiza sozinho (a cada 5 minutos).
- Bolões somem automaticamente após o horário limite do dia do sorteio, ou quando marcados como indisponíveis.
- **Modo tablet** (`?tablet` no final do endereço): "Quero esta cota" mostra um QR code para o cliente
  continuar no próprio celular.
- Janela "Como chegar" com mapa e endereço, aviso fora do horário de atendimento e cópia local
  dos dados para o caso de a planilha ficar fora do ar.

## Decisões técnicas

- **Um único arquivo HTML**, em JavaScript e CSS puros, sem build e sem dependências externas
  (a biblioteca de QR code, MIT, está embutida).
- **Google Sheets como "banco de dados"**, lido via publicação na web, para o dono atualizar sem mexer em código.
- **Segurança:** dados da planilha entram na página com `textContent` (sem `innerHTML`) e só links `https` são aceitos nas fotos.
- Não há servidor, login ou pagamento no site, o que reduz bastante a superfície de ataque.

## Como configurar

1. Crie uma planilha com as colunas de [`docs/modelo-planilha-boloes.csv`](docs/modelo-planilha-boloes.csv).
2. Compartilhe como "qualquer pessoa com o link: leitor" e publique na web (Arquivo → Compartilhar → Publicar na Web).
3. No bloco `CONFIG` do `index.html`, preencha os endereços da planilha, o WhatsApp e os dados da loja.
4. Publique com GitHub Pages (Settings → Pages → branch `main`).

### Colunas da planilha

| Coluna | Descrição |
|---|---|
| `jogo` | Mega-Sena, Lotofácil, Quina etc. |
| `descricao` | Ex.: "Bolão de 20 cotas - 10 jogos de 7 dezenas" |
| `valor_cota` | Valor da cota |
| `preco_total` | Total a pagar (igual ao recibo). Se vazio, o site estima cota + tarifa de serviço |
| `disponivel` | `sim` ou `não` |
| `data_sorteio` | `dd/mm/aaaa` |
| `numeros` | Opcional: dezenas em texto |
| `foto` | Link da foto do recibo no Google Drive |

## O que fica público (e por quê)

- O código inteiro e os endereços da planilha: a planilha é **somente leitura** para o público; só o dono edita.
- O WhatsApp e o Instagram da loja: já são canais divulgados do negócio.
- As **fotos dos recibos não estão neste repositório**: ficam no Google Drive da loja, com os dados pessoais já censurados.
- Não há senhas, chaves de API nem dados de clientes em nenhum arquivo.

## Aviso

Projeto independente, sem vínculo oficial com a Caixa Econômica Federal.
