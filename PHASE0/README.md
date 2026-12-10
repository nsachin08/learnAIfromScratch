# System Foundation

```
Install Ubuntu

wsl --install -d Ubuntu-24.04

```

```
SETUP Python Environments 

curl -LsSf https://astral.sh/uv/install.sh | sh
uv python install 3.12
uv venv
source .venv/bin/activate  # or .venv\Scripts\activate on Windows
uv pip install numpy matplotlib jupyter
```

```
SETUP NodeJS with PNPM

curl -fsSL https://fnm.vercel.app/install | bash
fnm install 22
fnm use 22

npm install -g pnpm

node -e "console.log('Node', process.version)"

```

```
SETUP RUST 

curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

rustc --version
cargo --version


```


```
SETUP JULIA

curl -fsSL https://install.julialang.org | sh

julia -e 'println("Julia ", VERSION)'

```