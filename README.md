<div align="center">

  <img src="banner.png" alt="Pacu" width="1628">

  <h3>Pacu</h3>

  An independently developed UCI chess engine.
  <br>
  <br>
  <a href="https://github.com/theveryheavy/Pacu/issues">Report a problem</a>
  ·
  <a href="https://lichess.org/@/Pacu_Bot">Play against Pacu on Lichess</a>

  <p>
    <a href="https://lichess.org/@/Pacu_Bot"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Flichess.org%2Fapi%2Fuser%2FPacu_Bot&query=%24.perfs.blitz.rating&label=Blitz&suffix=%20Elo&color=blue" alt="Pacu Lichess blitz rating"></a>
    <a href="https://lichess.org/@/Pacu_Bot"><img src="https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Flichess.org%2Fapi%2Fuser%2FPacu_Bot&query=%24.perfs.rapid.rating&label=Rapid&suffix=%20Elo&color=blue" alt="Pacu Lichess rapid rating"></a>
    <a href="https://github.com/theveryheavy/Pacu/commits/main"><img src="https://img.shields.io/badge/Development-in%20progress-blue" alt="Development in progress"></a>
    <a href="https://github.com/theveryheavy/Pacu/releases"><img src="https://img.shields.io/badge/Release-not%20published-lightgrey" alt="No release published"></a>
    <a href="https://github.com/theveryheavy/Pacu"><img src="https://visitor-badge.laobi.icu/badge?page_id=theveryheavy.Pacu&left_text=README%20views&right_color=blue" alt="Approximate README views"></a>
  </p>

</div>

## Overview

Pacu is a UCI chess engine written in Rust. It analyzes standard chess positions and returns moves to a compatible chess GUI.

The default engine uses classical evaluation and iterative-deepening search, with optional multi-threaded search. Its experimental NNUE implementation is disabled by default and has no trained network.

The Part I build scored an estimated **2236.2 ± 8.7 Elo** (95% interval) over 7,120 games at 250 ms per move against Stockfish 17.1 nominal rating anchors. This estimate applies to that build and setup, not an official or universal rating. In a separate 300-game paired match at 100 ms per move, Part IV (4 threads) scored **+127.0 ± 27.4 Elo** over Part III (1 thread).

## Watch Pacu

[![Pacu's current game on Lichess](https://lichess-pacu-position-live.vercel.app/api/chess)](https://lichess.org/@/Pacu_Bot/tv)

## Availability

This is Pacu's public project page. There are no downloadable builds, GitHub Releases or source code published yet.

The Lichess ratings update from Pacu's public profile. The README view counter is third-party and may not match GitHub's own traffic numbers.

## Credits

The banner uses [BoldPixels](https://github.com/YukiPixels/Boldpixels) by [Yūki (@YukiPixels)](https://linktr.ee/yukipixels), licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).

## Contributing

Use [GitHub Issues](https://github.com/theveryheavy/Pacu/issues) to report problems or ask project questions (for that use blank issue template). Documentation and project-page contributions are welcome.
