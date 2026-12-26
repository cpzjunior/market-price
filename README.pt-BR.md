| 🇺🇸 [en](README.md) | 🇧🇷 [pt-BR](README.pt-BR.md) |
|---|---|

# Market Price

Lista de cotações compacta e calculadora de moedas em uma única página. Sem conta, sem chave e sem instalar nada.

**Abra: <https://cpzjunior.github.io/market-price/>**

Disponível em inglês (padrão), espanhol e português. O idioma é escolhido em **Edit**.

> [!NOTE]
> Somente para uso pessoal. Os preços podem estar atrasados ou errados. Veja o [Aviso legal](#aviso-legal).

## Uso

- **Mercado** mostra a sua lista: moedas, cripto, ações, fundos e índices da B3 e ações dos EUA.
- **Calculadora** converte moedas e cripto, sempre mostrando de onde vem a cotação. Para ações, digite o preço que aparece na lista. Escolha compra ou venda e, se houver, digite a taxa de corretagem em %: ela é somada na compra e descontada na venda.
- **Editar** muda a lista, o idioma e o tema. Digite um código ou nome, como `petr4` ou `apple`, e escolha uma sugestão. Um código que não é sugerido também funciona.

Também dá para colar o código de um widget do TradingView, ou o link de outra lista, para importar os símbolos.

### Sua lista em um link

O endereço guarda a lista, então pode ser salvo nos favoritos ou compartilhado:

```
https://cpzjunior.github.io/market-price/?s=btcusd,usdbrl,ibov,bpac11
```

| Tipo | Como escrever | Exemplos |
|---|---|---|
| Moedas e cripto | os dois códigos juntos | `usdbrl`, `btcusd`, `ethbrl` |
| B3 | o código | `petr4`, `bova11`, `ibov` |
| Outros | `BOLSA:CÓDIGO`, como no TradingView | `NYSE:IBM` |

Acrescente `&t=light` para o tema claro. O navegador também lembra a lista, o tema e o idioma. Um link compartilhado leva a lista e o tema, mas não o idioma.

### Como app ou janela flutuante

Os widgets da tela inicial e da área de trabalho não exibem páginas web, então a página não vira um widget de verdade. A opção mais próxima em cada sistema:

| Sistema | Como instalar | Manter acima das outras janelas |
|---|---|---|
| Windows 10 e 11 | No Edge ou no Chrome, instale a página como app | [PowerToys](https://learn.microsoft.com/pt-br/windows/powertoys/always-on-top), com `Win + Ctrl + T` |
| Linux | No Chrome ou no Chromium, instale a página como app | Na maioria dos ambientes, clique com o botão direito na barra de título e escolha manter a janela no topo |
| macOS 14 ou mais recente | No Safari, **Arquivo > Adicionar ao Dock**; ou instale pelo Chrome | O sistema não oferece |
| Android | No Chrome, abra o menu e adicione a página à tela inicial | Não se aplica |
| iPhone e iPad | No Safari, **Compartilhar > Adicionar à Tela de Início** | Não se aplica |

No Chrome para computador, a opção fica em **Mais > Transmitir, salvar e compartilhar > Instalar página como app**.

O app instalado pode começar com a lista padrão. Nesse caso, abra **Editar > Importar do TradingView** e cole o link da sua lista.

## Fontes de dados

| Onde | Fonte | Atualização |
|---|---|---|
| Mercado | [Widget do TradingView](https://br.tradingview.com/widget/) | Tempo real para moedas e cripto. Bolsas têm atraso, marcado com um **D** laranja. |
| Calculadora, moedas | [AwesomeAPI](https://docs.awesomeapi.com.br/api-de-moedas) | Pode ter horas. A página mostra o horário e destaca cotações antigas. |
| Calculadora, cripto | [Coinbase](https://docs.cdp.coinbase.com/coinbase-app/track-apis/exchange-rates) | Atual |

As duas abas usam fontes diferentes, então os valores podem variar um pouco. A página não consegue ler os preços de dentro do widget do TradingView.

## Privacidade

Este projeto não tem servidor, estatísticas de acesso nem cookies. A lista e as suas opções ficam no endereço e no seu navegador. As fontes acima recebem as consultas que o seu navegador faz a elas, e a página é hospedada pelo GitHub.

## Desenvolvimento

Tudo está no [`index.html`](index.html), sem dependências nem etapa de build. Para testar, abra o arquivo no navegador.

Para adicionar um idioma, copie um dos blocos de `TEXTS`, traduza e inclua o idioma no menu, em `locale()` e no endereço do TradingView.

## Contribuindo

Contribuições são bem-vindas! Para reportar bugs, sugerir funcionalidades ou esclarecer dúvidas, abra uma issue. Consulte o [CONTRIBUTING.pt-BR.md](CONTRIBUTING.pt-BR.md) para mais detalhes.

## Aviso legal

- Este é um projeto pessoal, fornecido "no estado em que se encontra", sem garantias. Não é recomendação de investimento.
- Não é afiliado nem endossado por TradingView, Coinbase, AwesomeAPI ou B3. Nomes e marcas pertencem aos seus donos.
- A licença MIT abrange o código, e não os dados de mercado nem o widget do TradingView, que seguem os [termos](https://br.tradingview.com/policies/) dos seus donos. Mantenha a atribuição ao TradingView se reutilizar a página.

## Licença

[MIT](LICENSE)
