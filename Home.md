Welcome to the ATAC wiki!

![Demo Animation](./demo.gif)

# Description

ATAC is **A**rguably a **T**erminal **A**PI **C**lient. It is based on well known clients such as Postman, Insomnia or even Bruno, but inside your terminal without any specific graphical environment needed.

The philosophy of ATAC is to be free, account-less and offline for now and forever.

# How to use

## Binary

The binaries from the latest release can be found [here](https://github.com/Julien-cpsn/ATAC/releases/latest)

> [!IMPORTANT]
> Don't forget to run it from a terminal. For example, you can add the binary into your PATH. You won't be able to run it like other graphical applications since it needs CLI arguments.

For more:

```
atac -h
```

## Compile by yourself

> [!IMPORTANT]
> First, make sure your rust version is at least 1.76

Simply clone the repository and use:

```bash
cargo run -- -h
```

> Build latest release 
> ```bash
> cargo build --release
> ```

# Homepage

![image](https://github.com/Julien-cpsn/ATAC/assets/64107022/863f4b4c-27c2-410a-8a1c-816824b2c1a9)