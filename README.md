[![CoderBlood — code runs in my blood.](./coderblood.png)](https://blood-lang.org/)

[`hello.blood`](./hello.blood)

```blood
namespace hello

pub fn main() needs { std.sys.Stdio } fails { std.sys.IoError } {
    std.sys.Stdio.write_out("Hello, Blood!\n")?
}
```
