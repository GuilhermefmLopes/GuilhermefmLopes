# Hi, I'm Guilherme Lopes

IT Systems & Programming student at ESGT (Politécnico de Santarém) and 42 Lisbon alum, focused on backend development, systems programming, and Linux infrastructure.

## Highlighted Project

### [**Tabuleiro de Cartas (Demo)**](https://github.com/GuilhermefmLopes/tabuleiro-de-cartas-demo) — Points of You Tool Simulator

Single-window desktop card-board application written in **Odin + raylib** for a certified practitioner and used in live client sessions. *(This public demo ships the exact application code with placeholder artwork; a self-contained Windows `.exe` is available under [Releases](https://github.com/GuilhermefmLopes/tabuleiro-de-cartas-demo/releases/latest).)*

<a href="https://github.com/GuilhermefmLopes/tabuleiro-de-cartas-demo">
  <img src="https://raw.githubusercontent.com/GuilhermefmLopes/tabuleiro-de-cartas-demo/main/docs/screenshots/02-tabuleiro-3-cartas.png" alt="Tabuleiro de Cartas — 3-card board screenshot" width="640" />
</a>

- **Image-driven layouts:** detects card slot positions at load time from magenta marker pixels painted on each board PNG — no hardcoded coordinates.
- **State-machine UI:** full keyboard/mouse parity, multi-deck support, up to 10 simultaneous board instances, and event-driven rendering (`EnableEventWaiting`) for near-zero idle CPU usage.
- **Single-binary distribution:** embeds all assets at compile time (`#load` / `#load_directory`) with lazy GPU texture decoding.

## Other Public Repositories

- [**42-lisbon**](https://github.com/GuilhermefmLopes/42-lisbon) — 42 Lisbon Common Core projects in C and Linux systems (`libft`, `ft_printf`, `get_next_line`, `minitalk`, `Born2beroot`).
- [**AqMinishell**](https://github.com/GuilhermefmLopes/AqMinishell) — Minimal UNIX shell in C (`fork`/`execvp`, background jobs with `SIGCHLD` reaping, builtins, command history, and environment management).
- [**ESW-Blackjack**](https://github.com/GuilhermefmLopes/ESW-Blackjack) — Blackjack game in Java separating game engine logic from JavaFX GUI and console interfaces, with Maven unit tests.
- [**Asteroids-game**](https://github.com/GuilhermefmLopes/Asteroids-game) — Classic Asteroids arcade game implemented in Python with Pygame.
- [**bookbot**](https://github.com/GuilhermefmLopes/bookbot) — Python CLI tool for book word and character frequency analysis.

## Self-Hosted Infrastructure

- **Home Server** — Self-hosted Linux infrastructure running Docker and Tailscale (media services, game servers, and a shared environment for university group projects).

## Stack

`Odin` · `C` · `Java` · `Python` · `SQL` · `TypeScript` · `Linux` · `Docker` · `Git` · `Make` · `Tailscale`
