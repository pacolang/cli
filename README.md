# CLI

Options, arguments, subcommands and help for command-line programs, for [Paco](https://github.com/pacolang/paco).

**Read this in:** **English** · [Português](README.pt-BR.md) · [Español](README.es.md)

An official library of the [Paco](https://github.com/pacolang/paco) ecosystem, kept out of `stdlib` by [RFC 0015](https://github.com/pacolang/rfcs/blob/main/text/0015-standard-library-scope.md). It imports `stdlib` and nothing else.

## Installation

List it in your `paco.mod` and run `paco get`:

```toml
[dependencies]
"github.com/pacolang/cli" = "v0.1.0-rc.1"
```

A version that ends in `-rc.N` is a release candidate. The final version comes when no bug is known in it.

## Usage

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

## Rules

- A `Command` is a value: it has options (`Flag::switch`, `Flag::value`), arguments (`Arg::required`, `optional`, `many`, `trailing`) or subcommands (`command`).
- `parse_env()` reads the arguments of the program. `--help` and `--version` print and end with status 0; arguments that do not fit print an error on stderr and end with status 2.
- `parse(&args)` does the same without ending the program: its `Err` is a `Stop` with the text and the status. `help()` gives the text of `--help`.
- Options are written `--name value`, `--name=value`, `-n value`, `-nvalue` or `-n=value`, and switches can be joined, as in `-lq`. An option given twice is an error unless it is `repeated()`.
- A value that starts with `-` needs the `=` form. After `--`, everything is an argument.
- An unknown option, subcommand or value gets a tip with the closest one.
- Declaring a name twice, or asking `Matches` for a name that was not declared, is a bug in the program and panics.

## Contributing

Run `paco test` before opening a pull request. A change to what the library accepts or writes starts as an issue in [`pacolang/paco`](https://github.com/pacolang/paco/issues).

## License

Apache License, Version 2.0. See [`LICENSE`](LICENSE).
