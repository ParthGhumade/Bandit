<div align="center">

<img src="assets/banner.svg" alt="OverTheWire Bandit — Levels 00 to 33 Completed" width="100%" />

<br />

**Collected artifacts from completing [OverTheWire: Bandit](https://overthewire.org/wargames/bandit/) (Levels `00` → `33`).**

Every level password, saved SSH private key, and the final completion proof from `bandit33`.

</div>

---

> [!WARNING]
> **Spoiler Notice:** This repository stores solved passwords ([`pass.txt`](pass.txt)) and private SSH keys (`ssh_14.private`, `ssh_17.private`, `ssh_26.private`) for personal archival. If you haven't played Bandit yet, try solving the levels yourself first—it's much more fun!

---

## Victory Proof

Final output from `bandit33@bandit:~/README.txt` after clearing the last available level:

<div align="center">
  <img src="success_screenshot.png" alt="bandit33 terminal screenshot showing cat README.txt completion message" width="100%" />
</div>

<details>
<summary><strong>View raw completion text (<code>success.txt</code>)</strong></summary>

```text
Congratulations on solving the last level of this game!

At this moment, there are no more levels to play in this game. However, we are constantly working
on new levels and will most likely expand this game with more levels soon.
Keep an eye out for an announcement on our usual communication channels!
In the meantime, you could play some of our other wargames.

If you have an idea for an awesome new level, please let us know!
```

</details>

---

## Level Completion Matrix

<img src="assets/progress.svg" alt="Bandit level completion matrix showing levels 00 through 33 solved" width="100%" />

---

## Skill Progression

<img src="assets/timeline.svg" alt="Skill progression across Bandit phases 00 to 33" width="100%" />

---

## Collected Artifacts

| File | Description |
| :--- | :--- |
| [`pass.txt`](pass.txt) | Passwords for `bandit0` through `bandit33` (notes where SSH keys are required, plus `p34= no level here`). |
| [`ssh_14.private`](ssh_14.private) | Private SSH key captured to access `bandit14`. |
| [`ssh_17.private`](ssh_17.private) | Private SSH key captured to access `bandit17`. |
| [`ssh_26.private`](ssh_26.private) | Private SSH key captured to access `bandit26`. |
| [`success.txt`](success.txt) | Plain-text copy of the final `README.txt` message from `bandit33`. |
| [`success_screenshot.png`](success_screenshot.png) | Terminal screenshot proving completion of `bandit33`. |

---

## Quick Reference

```text
Host : bandit.labs.overthewire.org
Port : 2220
Range: bandit0 → bandit33 (34 levels)
```

> Using the saved keys requires strict file permissions on Unix-like systems:
>
> ```bash
> chmod 600 ssh_14.private ssh_17.private ssh_26.private
> ssh -i ssh_14.private bandit14@bandit.labs.overthewire.org -p 2220
> ```

---

## What's Next?

With Bandit finished, the next wargames on [OverTheWire](https://overthewire.org/wargames/) are **Natas** (web security), **Leviathan** (Linux/ELF basics), and **Krypton** (cryptography).

<div align="center">
  <sub>Archived after reaching <code>bandit33</code> · Ready for level 34 whenever it drops.</sub>
</div>
