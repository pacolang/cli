# CLI

Opciones, argumentos, subcomandos y ayuda para programas de línea de comandos, para [Paco](https://github.com/pacolang/paco).

**Léelo en:** [English](README.md) · [Português](README.pt-BR.md) · **Español**

Una biblioteca oficial del ecosistema de [Paco](https://github.com/pacolang/paco), fuera de `stdlib` por la [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). Importa `stdlib` y nada más.

## Instalación

Añádela a tu `paco.mod` y ejecuta `paco get`:

```toml
[dependencies]
"github.com/pacolang/cli" = "v0.1.0-rc.1"
```

Una versión que termina en `-rc.N` es una release candidate. La versión final sale cuando no haya errores conocidos en ella.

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

## Reglas

- Un `Command` es un valor: tiene opciones (`Flag::switch`, `Flag::value`), argumentos (`Arg::required`, `optional`, `many`, `trailing`) o subcomandos (`command`).
- `parse_env()` lee los argumentos del programa. `--help` y `--version` imprimen y terminan con estado 0; los argumentos que no encajan imprimen un error en stderr y terminan con estado 2.
- `parse(&args)` hace lo mismo sin terminar el programa: su `Err` es un `Stop` con el texto y el estado. `help()` devuelve el texto de `--help`.
- Las opciones se escriben `--nombre valor`, `--nombre=valor`, `-n valor`, `-nvalor` o `-n=valor`, y las que no llevan valor se pueden juntar, como en `-lq`. Una opción dada dos veces es un error, salvo que sea `repeated()`.
- Un valor que empieza con `-` necesita la forma con `=`. Después de `--`, todo es argumento.
- Una opción, un subcomando o un valor desconocido recibe una pista con el más parecido.
- Declarar un nombre dos veces, o pedir a `Matches` un nombre que no se declaró, es un error del programa y causa panic.

## Contribuir

Ejecuta `paco test` antes de abrir un pull request. Un cambio en lo que la biblioteca acepta o escribe empieza como una issue en [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## Licencia

Apache License, versión 2.0. Consulta [`LICENSE`](LICENSE).
