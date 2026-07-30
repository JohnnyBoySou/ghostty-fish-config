# ghostty-fish-config

Tema **Sousa Nebula** para Fish, Starship, Ghostty e Kitty. O visual combina
um caminho Powerline em degradê azul-roxo, módulos contextuais em cápsulas e
uma paleta consistente em todo o terminal.

## Visual

<p align="center">
  <img src="assets/terminal-preview.png" alt="Preview do tema Sousa Nebula no Ghostty" width="100%">
</p>

## Recursos

- caminho em degradê com ícones de home, pasta e repositório Git;
- branch, status Git e ambientes de desenvolvimento em cápsulas;
- indicadores contextuais para Node, Bun, Rust, Go, Python e Docker;
- duração, bateria e horário no prompt direito;
- prompt transitório: comandos antigos são compactados para `❯`;
- cores coordenadas para sintaxe, autosuggestions e completions do Fish;
- tema Ghostty com transparência, blur, seleção e cursor personalizados;
- tema Kitty equivalente, incluindo abas Powerline.

## Requisitos

- Fish 3.7 ou mais recente;
- [Starship](https://starship.rs/);
- [JetBrainsMono Nerd Font](https://www.nerdfonts.com/);
- Ghostty ou Kitty;
- Git e [Fisher](https://github.com/jorgebucaran/fisher).

As integrações usam `zoxide`, `fzf`, `fd`, `bat`, `delta`, `eza`, Bun e NVM
quando essas ferramentas estão instaladas. Todas são verificadas antes do uso.

## Instalação

Faça backup da configuração existente antes de copiar os arquivos:

```fish
cp -R ~/.config/fish ~/.config/fish.backup
cp ~/.config/starship.toml ~/.config/starship.toml.backup
```

Clone o projeto:

```fish
git clone https://github.com/JohnnyBoySou/ghostty-fish-config.git
cd ghostty-fish-config
```

Instale a configuração do Fish e do Starship:

```fish
mkdir -p ~/.config/fish/conf.d ~/.config/fish/functions ~/.config/fish/scripts
cp fish/config.fish ~/.config/fish/config.fish
cp fish/fish_plugins ~/.config/fish/fish_plugins
cp fish/conf.d/*.fish ~/.config/fish/conf.d/
cp fish/functions/*.fish ~/.config/fish/functions/
cp fish/scripts/*.fish ~/.config/fish/scripts/
cp starship/starship.toml ~/.config/starship.toml
fisher update
```

Para Ghostty:

```fish
mkdir -p ~/.config/ghostty/themes
cp ghostty/config.ghostty ~/.config/ghostty/config.ghostty
cp ghostty/themes/sousa-nebula ~/.config/ghostty/themes/sousa-nebula
```

Para Kitty:

```fish
mkdir -p ~/.config/kitty
cp kitty/kitty.conf ~/.config/kitty/kitty.conf
```

Reinicie o shell:

```fish
exec fish
```

No Ghostty, a configuração também pode ser recarregada com `Ctrl+Shift+,`.
O blur depende do suporte oferecido pelo compositor do sistema.

## Personalização

- Paleta do Fish: `fish/conf.d/colors.fish`
- Degradê e ícones: `fish/scripts/gradient_pwd.fish`
- Prompt e cápsulas: `starship/starship.toml`
- Cores do Ghostty: `ghostty/themes/sousa-nebula`
- Cores e abas do Kitty: `kitty/kitty.conf`
