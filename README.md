# ronix

<!-- simit:badges:start -->

[![CI](https://img.shields.io/badge/CI-managed-2088ff)](.github/workflows/ci.yaml) [![Nix](https://img.shields.io/badge/Nix-drift-5277c3)](flake.nix) [![crates.io](https://img.shields.io/badge/crates.io-ready-f46623)](https://crates.io/crates/ronix)

<!-- simit:badges:end -->

Bidirectional conversion between [RON](https://github.com/ron-rs/ron/) and Nix expressions, as a Rust library and Nix flake. Serialize Rust structs to Nix attribute sets, parse RON strings into Nix, or convert in pure Nix with `toRON` and `fromRON`.

## Quick start

```toml
[dependencies]
ronix = "0.1"
serde = { version = "1", features = ["derive"] }
```

```rust
use serde::Serialize;

#[derive(Serialize)]
struct FanCurve {
    name: String,
    temp: u32,
    pwm: u8,
}

let curve = FanCurve { name: "cpu".into(), temp: 60, pwm: 150 };
let nix = ronix::to_nix(&curve).unwrap();
// {
//   name = "cpu";
//   temp = 60;
//   pwm = 150;
// }
```

## API

| Function | Description |
|---|---|
| `to_nix(value)` | Serialize any `Serialize` type to a Nix expression string |
| `to_nix_module(value, attr_path)` | Same, wrapped in a NixOS module (`_: { attr.path = …; }`) |
| `ron_to_nix(ron)` | Parse a RON string and convert to Nix |
| `ron_to_nix_module(ron, attr_path)` | Parse RON and wrap in a NixOS module |
| `escape_nix_string(s)` | Escape a string for embedding in Nix |

### RON → Nix

```rust
let nix = ronix::ron_to_nix(r#"(poll_ms: 2000, name: "hello")"#).unwrap();
assert!(nix.contains("poll_ms = 2000;"));
```

### NixOS modules

```rust
let nix = ronix::to_nix_module(&config, "services.myapp.settings").unwrap();
// _: {
//   services.myapp.settings = {
//     ...
//   };
// }
```

### CLI helpers

Enable the `cli` feature for a reusable clap argument struct you can embed in your binary:

```toml
[dependencies]
ronix = { version = "0.1", features = ["cli"] }
clap = { version = "4", features = ["derive"] }
```

```rust
use clap::Parser;

#[derive(Parser)]
struct MyCli {
    #[command(flatten)]
    ronix: ronix::cli::RonixArgs,
}

fn main() -> Result<(), ronix::Error> {
    let cli = MyCli::parse();
    cli.ronix.execute()
}
```

## Nix library

Add the flake as an input to convert between Nix values and RON in pure Nix:

```nix
{
  inputs.ronix.url = "github:caniko/ronix";

  outputs = { ronix, ... }: {
    # Nix → RON
    ronString = ronix.lib.toRON 0 {
      name = "hello";
      count = 42;
    };

    # RON → Nix
    nixValue = ronix.lib.fromRON ''(name: "hello", count: 42)'';

    # Read a .ron file directly
    config = ronix.lib.importRON ./config.ron;
  };
}
```

### Type constructors

Use `mkRON` for RON types without a direct Nix equivalent:

```nix
{ mkRON, ... }: {
  char   = mkRON "char" "A";
  opt    = mkRON "optional" "value";    # Some("value")
  none   = mkRON "optional" null;       # None
  tuple  = mkRON "tuple" [ 1 2 3 ];
  enum_  = mkRON "enum" "Variant";      # unit variant
  map    = mkRON "map" [ { key = "a"; value = 1; } ];
}
```

### NixOS service helper

```nix
{ pkgs, ronix, ... }: {
  config = ronix.nixosHelpers.mkRonService {
    name = "smartcool";
    package = pkgs.smartcool;
    settings = { temp_target = 65; fan_mode = "auto"; };
    execStart = "${pkgs.smartcool}/bin/sc daemon -c /etc/smartcool/config.ron";
  };
}
```

Generates `/etc/smartcool/config.ron` and a matching systemd service.

## Supported types

| Rust / RON | Nix output |
|---|---|
| `bool` | `true` / `false` |
| integers | `42`, `-7` |
| floats | `2.5`, `1.0` |
| `String` / `&str` | `"hello"` (escaped) |
| `Vec<T>` / sequences | `[ ... ]` |
| structs / maps | `{ key = value; ... }` |
| `Option<T>` | `Some` unwraps, `None` omits the field |
| `char` | `"c"` |

ronix automatically escapes Nix interpolation syntax (`${...}`).

## Building with Nix

```sh
nix build    # build the crate
nix flake check   # run tests, clippy, and fmt
nix develop  # enter a dev shell with cargo, clippy, rustfmt
```

## CI

GitHub Actions runs `nix flake check` (tests, clippy, and fmt) on every push and pull request.

## License

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).
