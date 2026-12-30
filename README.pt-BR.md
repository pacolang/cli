# CLI

Opções, argumentos, subcomandos e ajuda para programas de linha de comando, para [Paco](https://github.com/pacolang/paco).

**Leia em:** [English](README.md) · **Português** · [Español](README.es.md)

Uma biblioteca oficial do ecossistema da [Paco](https://github.com/pacolang/paco), fora da `stdlib` pela [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa a `stdlib` e mais nada.

## Instalação

Liste no seu `paco.mod` e rode `paco get`:

```toml
[dependencies]
"github.com/pacolang/cli" = "v0.1.0-rc.1"
```

Uma versão que termina em `-rc.N` é uma release candidate. A versão final sai quando não houver bug conhecido nela.

## Uso

```paco
use github.com/pacolang/cli;

fn main() {
    let app = cli::Command::new("greet")
        .about("Says hello")
        .version("1.0.0")
        .flag(cli::Flag::switch("loud").short('l').help("Shout"))
        .flag(cli::Flag::value("lang", "LANG").help("The language").choice("en").choice("pt"))
        .arg(cli::Arg::required("NAME").help("Who to greet"));
    let matches = app.parse_env();
    let hello = if *matches.value("lang").unwrap_or(&"en") == "pt" { "Oi, " } else { "Hello, " };
    let text = hello + *matches.value("NAME").unwrap();
    print(if matches.has("loud") { text.to_upper() } else { text });
}
```

## Regras

- Um `Command` é um valor: tem opções (`Flag::switch`, `Flag::value`), argumentos (`Arg::required`, `optional`, `many`, `trailing`) ou subcomandos (`command`).
- `parse_env()` lê os argumentos do programa. `--help` e `--version` imprimem e terminam com status 0; argumentos que não servem imprimem um erro no stderr e terminam com status 2.
- `parse(&args)` faz o mesmo sem encerrar o programa: o `Err` é um `Stop` com o texto e o status. `help()` devolve o texto do `--help`.
- Opções são escritas `--nome valor`, `--nome=valor`, `-n valor`, `-nvalor` ou `-n=valor`, e as que não têm valor podem ser juntadas, como em `-lq`. Uma opção dada duas vezes é um erro, a menos que seja `repeated()`.
- Um valor que começa com `-` precisa da forma com `=`. Depois de `--`, tudo é argumento.
- Uma opção, um subcomando ou um valor desconhecido recebe uma dica com o mais parecido.
- Declarar um nome duas vezes, ou pedir ao `Matches` um nome que não foi declarado, é um bug do programa e causa panic.

## Contribuindo

Rode `paco test` antes de abrir um pull request. Uma mudança no que a biblioteca aceita ou escreve começa como uma issue em [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licença

Apache License, versão 2.0. Veja [`LICENSE`](LICENSE).
